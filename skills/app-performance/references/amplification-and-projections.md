# Amplification, Projections & Storage Boundaries

Application-layer scaling failures rarely stem from raw CPU speed; they stem from **amplification** — reading, serializing, transferring, or rewriting orders of magnitude more bytes and objects than the logical operation requires.

---

## 1. Read, Write & Space Amplification

DDIA Ch. 4 defines **write amplification** as the total bytes (or I/O operations) written divided by the minimum payload bytes of an append-only write. The same lens governs application storage boundaries:

| Amplification type | Definition | Classic application failure | Concrete fix |
|---|---|---|---|
| **Read amplification** | Bytes or requests read ÷ bytes actually rendered or needed | Fetching `N` full JSON/object-store blobs (e.g., 50 KB each) just to render a list of `(id, title, status)` | Query a narrow read projection / metadata index (`O(1)` request, tiny rows); hydrate the full blob only on detail view |
| **Write amplification** | Bytes or requests written ÷ logical delta bytes changed | Reloading, mutating, re-encoding, and overwriting a 100 KB aggregate blob inside a loop of `N = 500` items (`50 MB` read + `50 MB` written for `~50 KB` of delta — `~1,000x` write amplification, `O(N^2)` I/O) | Batch mutations in memory and write once, carry state across OCC steps, or append immutable delta records/events |
| **Space amplification** | Total stored bytes ÷ logical dataset size | Copying full multi-KB payloads into every denormalized fan-out view or cache entry | Store compact IDs + narrow display attributes in projections; reference content-addressed blobs for heavy payloads |

### Storage Locality Cuts Both Ways (DDIA Ch. 3)

Storing an aggregate as a single continuous document/blob (JSON, Protobuf, CBOR) gives **storage locality** only when you regularly read *most of the document at once*. As DDIA Ch. 3 warns:

- Reading a small field from a huge blob forces the store and application to transfer and parse the entire blob.
- Updating a small field in a document or object-store blob rewrites the entire blob.
- **Rule of thumb:** Keep mutable blobs small (tens of KB, not multi-MB). Once an entity accumulates unbounded children (comments, audit entries, sync items, attachments), split children into separate records or an append-only log instead of growing one giant document.

---

## 2. Separating Write Aggregates from Narrow Read Projections (CQRS)

DDIA Ch. 1, Ch. 3, and Ch. 13 frame every data system around two distinct roles:

- **System of record (write path):** Optimized for authoritative mutations, invariants, and sequential/minimal writes. Work performed here is **eager precomputation**.
- **Derived data (read path / projections / materialized views):** Redundant representations derived from the system of record so common reads execute in `O(1)` without joining, scanning, or hydrating heavy aggregates. Work left for query time is **lazy evaluation**.

### Projection Design Rules (DDIA Ch. 3 & Ch. 12)

1. **Narrow by default:** Include only the columns/fields required by the list, search, or summary screen (e.g., `id`, `tenant_id`, `status`, `updated_at`, `title`, `item_count`, `blob_key`). Never copy raw markdown bodies, binary payloads, or nested arrays into summary projections.
2. **Reproducible from source of truth (DDIA Ch. 3):** You must always be able to drop a read projection and rebuild it by replaying source records/events in exact order with the same code. Never store unique user input *only* inside a derived view.
3. **Deterministic derivation (DDIA Ch. 3):** Event/projection handlers must produce identical output on replay. If a derived field depends on time-varying external data (exchange rates, tax tables, pricing tiers), embed that context in the source event/record at write time or look up historical state at the event's timestamp.
4. **Decouple side effects from state derivation (DDIA Ch. 3):** Projection builders must be pure state reducers. Trigger external side effects (emails, webhooks, billing charges) from live command handling or an outbox—never inside a replayable view builder.
5. **Incremental View Maintenance over full rebuilds (DDIA Ch. 12):** Recomputing a full summary by scanning all `N` rows on every write (`REFRESH`-style) costs `O(N)` per update and goes stale between runs. Maintain projections incrementally (`O(delta)`) by applying each change directly to the affected summary key (e.g., incrementing counters, updating latest timestamp, upserting the changed list row).

### Keeping Projections in Sync Without Drift (DDIA Ch. 7)

Manual application-level dual writes (`await putBlob(); await upsertIndex();`) silently drift under crashes, partial failures, and concurrent reordering. Prefer:

1. **Single transactional boundary:** When write aggregate and narrow projection live in the same database, update both in one atomic transaction.
2. **Transactional outbox / CDC log:** When bridging two stores (e.g., DB + search index, or DB + object store), write the source mutation and outbox record atomically (or stream DB WAL via CDC) and let an idempotent consumer update derived projections in log order.
3. **Immutable blob first, metadata commit second:** For object-store + DB workflows (Section 4 below), write the immutable content-addressed blob first, then atomically commit the DB metadata/projection row referencing it. Orphan blobs from crashes are harmless and garbage-collected asynchronously; the index never points to a missing blob.

---

## 3. Carrying State Across Optimistic-Concurrency (OCC) Batch Loops

A frequent source of hidden `O(N^2)` latency and I/O is a batch processor that loops over `N` incoming items and calls a helper that **reloads, parses, mutates, re-encodes, and writes back** the same aggregate on every iteration.

### Anti-Pattern: Reload & Rewrite Inside the Loop (`O(N^2)`)

```ts
// BAD: For N = 500 items on a 100 KB aggregate:
// 500 GETs + 500 JSON.parse + 500 JSON.stringify + 500 PUTs (~100 MB I/O)
for (const item of incomingItems) {
  const { state, etag } = await store.loadAggregate(accountId); // O(size) every iteration!
  const next = applyItem(state, item);
  await store.saveAggregate(accountId, next, { ifMatch: etag });
}
```

### Fix A: Load Once, Apply Batch in Memory, Write Once (`O(N)` CPU, `O(1)` I/O)

When all `N` items target the same aggregate and do not require per-item external checkpoints:

```ts
// GOOD: 1 GET + 1 PUT on the happy path; reloads ONLY on OCC conflict.
export async function applyItemsToAggregate(
  store: AggregateStore,
  accountId: string,
  items: readonly Item[],
  maxConflicts = 5,
): Promise<AggregateState> {
  for (let attempt = 0; attempt <= maxConflicts; attempt++) {
    const { state, etag } = await store.loadAggregate(accountId);
    let next = state;
    for (const item of items) {
      next = applyItem(next, item);
    }
    const result = await store.trySaveAggregate(accountId, next, { ifMatch: etag });
    if (result.ok) return next;
    if (result.reason !== "conflict") throw result.error;
    // Reload ONLY when another writer raced us.
  }
  throw new Error(`OCC conflict budget exceeded for aggregate ${accountId}`);
}
```

### Fix B: Carry State + New Version Forward Across Checkpointed Steps

When a long-running batch must checkpoint every chunk of `B` items (e.g., to bound memory or commit intermediate progress), **carry the in-memory aggregate and newly returned `etag`/`version` directly into the next chunk** instead of reloading from storage:

```ts
// GOOD: Reloads ONLY on the first chunk or after an actual version conflict.
export async function applyChunksCarryForward(
  store: AggregateStore,
  accountId: string,
  chunks: readonly (readonly Item[])[],
): Promise<AggregateState> {
  let current = await store.loadAggregate(accountId);

  for (const chunk of chunks) {
    let saved = false;
    while (!saved) {
      let nextState = current.state;
      for (const item of chunk) {
        nextState = applyItem(nextState, item);
      }
      const res = await store.trySaveAggregate(accountId, nextState, {
        ifMatch: current.etag,
      });
      if (res.ok) {
        // Carry forward in-memory state + new etag; zero reload on happy path.
        current = { state: nextState, etag: res.newEtag };
        saved = true;
      } else if (res.reason === "conflict") {
        // Reload strictly on conflict, then replay only this chunk.
        current = await store.loadAggregate(accountId);
      } else {
        throw res.error;
      }
    }
  }
  return current.state;
}
```

### Fix C: Append Immutable Deltas Instead of Rewriting a Growing Blob

If an aggregate grows unboundedly over time (event log, sync ledger, activity feed), even `O(1)` writes per batch still rewrite `O(history_size)` bytes on every new batch. Switch from read-modify-write of a single blob to:

- **Append-only delta records** (DB rows, log segments, or immutable delta objects `deltas/<id>/<seq>.bin`) so each batch writes only `O(delta_bytes)`.
- **Periodic snapshot/compaction** asynchronously in the background so reads combine `latest_snapshot + recent_deltas`.

---

## 4. Object-Store + Metadata Index Patterns

Object storage (S3, R2, GCS, MinIO) excels at high-throughput `GET`/`PUT` of medium-to-large immutable blobs, not list/filter/sort queries across thousands of small files.

### Rules for Hybrid Object-Store + DB Workflows

1. **Never use object `LIST` + `N` `GET`s for UI lists, counts, or filters:** Maintain a narrow metadata table/projection in your transactional DB holding all fields needed for listing, sorting, filtering, authorization, and summary rendering.
2. **Store immutable, versioned keys (`<prefix>/<entityId>/<contentHashOrUlid>`):** Overwriting a fixed key in place invites stale CDN caches, read-modify-write races, and partial-update ambiguity. Immutable keys make object writes idempotent and cacheable forever.
3. **Commit order — blob first, metadata row second:**
   ```
   1. PUT immutable blob -> returns content_hash / object_key (conditional If-None-Match if deduplicating)
   2. TX: UPSERT metadata_projection(entity_id, object_key, summary_fields, version)
          WHERE version = expected_version
   3. Async GC: delete unreferenced/superseded object keys after a grace window
   ```
4. **Split hot headers from cold bodies:** If a detail page frequently reads 2 KB of structured metadata alongside a 5 MB attachment or raw artifact, store the 2 KB metadata in the DB row (or a separate small header object) and fetch the 5 MB body lazily or via a presigned direct download.
5. **Avoid tiny-object explosion:** Writing 10,000 objects of 200 bytes each incurs 10,000 HTTP round-trips and per-request pricing/latency overhead. Pack small records into DB rows or chunked manifest/segment objects (e.g., NDJSON/Parquet batches of 1–16 MB).

---

## 5. Streaming vs. Buffering

Buffering an entire export, import, or object payload in RAM turns `O(1)` memory into `O(total_bytes)` and causes GC pauses, OOM crashes, and latency cliffs before the first byte is processed.

- **Stream transforms end-to-end:** Pipe `ReadableStream` -> line/record decoder -> chunked batch processor (`TransformStream`) -> sink, keeping memory strictly `O(chunk_size)`.
- **In Rust:** Wrap `AsyncRead` in `tokio::io::BufReader`, decode incrementally (e.g., line-by-line NDJSON or framed chunks), and push batches into bounded channels (`tokio::sync::mpsc::channel(capacity)`) so slow sinks exert natural backpressure without unbounded heap growth.
- **Avoid double-buffering serialization:** Do not read a 50 MB object into a `Uint8Array`, convert to a UTF-8 `string`, `JSON.parse` into a giant JS object tree, clone via `.map()`, and `JSON.stringify` back — stream NDJSON/chunked frames or offload large format conversions to streaming parsers.
