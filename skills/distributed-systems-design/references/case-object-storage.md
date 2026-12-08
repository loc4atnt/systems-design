# Case: Object Storage (S3-style Blob Store)

Storing and serving immutable blobs by key over HTTP: user uploads, media, backups, data-lake files, build artefacts, model weights. Covers both building such a store and, more often, using a managed one well (Amazon S3, Google Cloud Storage, Azure Blob, Cloudflare R2, or self-hosted MinIO, Ceph RGW, SeaweedFS, Garage).

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (durability and placement, small objects and packing, metadata and listing, write path and multipart, using a store well) · Failure modes · Review checklist · Related

---

## When this applies

Use it when the system stores many large or numerous opaque files, needs to serve them at high aggregate bandwidth, or must keep them for years without loss. Also use it when reviewing how an application uses a bucket: key layout, upload flow, lifecycle, and access control are where most real problems live.

**Buy versus build.** Do not build an object store unless storage is the product or a hard constraint (sovereignty, air-gapped sites, cost at tens of petabytes with an operations team to match) forces it. A managed store gives strong consistency, erasure coding, scrubbing, and cross-region replication for a per-GB price that is hard to beat at small and medium scale. If you must self-host, run an existing system (MinIO or Garage for simplicity, Ceph for a unified block/file/object platform, SeaweedFS for very many small files) rather than writing one. The architecture sections below explain what those systems do, so you can configure and review them.

**The smaller version.** Up to tens of terabytes and a few hundred requests per second, one managed bucket with sensible key prefixes, pre-signed uploads, and a lifecycle rule is the whole design. Keep object metadata you query on (owner, status, tags) in your own database, not in bucket listings. The parts below about key design, multipart cleanup, pre-signed URLs, checksums at upload, lifecycle, and versioning still apply at that size. Placement, erasure coding, and metadata sharding only matter if you operate the store yourself.

## Scope questions that change the design

1. What is the object size distribution? Median and p99, not just the mean. A store full of 4 KB thumbnails and one full of 5 GB videos are different systems.
2. Read/write ratio and access pattern: write-once-read-rarely (backups), write-once-read-hot (media behind a CDN), or frequent overwrite (which objects are bad at)?
3. Durability and availability targets, separately. Losing data and being briefly unreachable have very different costs.
4. Do clients need to list by prefix, and how often? Listing drives the metadata design more than GET/PUT does.
5. Retention and deletion rules: legal hold, write-once (WORM) compliance, right-to-erasure deadlines?
6. Single region or multi-region? Is a regional outage a tolerated event or a data-loss event?
7. Who uploads: our servers or end-user devices directly? On which networks (mobile uploads fail and resume)?

## Scale sketch

Assume 5 PB of logical data, 20 billion objects, 30 percent growth a year.

- Mean object size: 5 PB / 20 billion = 250 KB. In practice the median is far smaller: often most objects are under 64 KB but hold only a few percent of the bytes. Plan for both ends.
- Raw capacity: triple replication needs 15 PB. Erasure coding 8+4 needs 5 x 12/8 = 7.5 PB. With 20 TB drives filled to 80 percent (16 TB usable), that is about 940 drives versus 470 drives. At this size the coding choice is a hardware budget decision.
- Metadata: 20 billion entries x about 500 bytes (key, version, size, checksum, placement, ACL, timestamps) = 10 TB, or 30 TB replicated three ways. It must sit on SSD and be sharded. This is a large database in its own right.
- Traffic: 100,000 GET/s x 250 KB average = 25 GB/s, about 200 Gbit/s of egress before a CDN absorbs the hot set. 20,000 PUT/s is 20,000 metadata commits per second.
- Repair: one failed 20 TB drive rebuilt onto a single spare at 150 MB/s takes 20 TB / 150 MB/s = about 37 hours. Spreading the rebuild across hundreds of drives (declustered placement) brings it to minutes or hours. With 8+4, rebuilding that drive reads 8 surviving fragments per lost fragment: roughly 8 x 20 TB = 160 TB of cluster reads, versus 20 TB with replication.

## Architecture

```
Client ──> LB ──> Front-end / API ──> Metadata service ──> Metadata store (range-sharded, replicated)
 │                    │  (auth, signing,         │
 │                    │   checksums)             └──> Placement / cluster map
 │                    ▼
 │              Storage nodes (disks: chunks, packed volumes, EC fragments)
 │                    ▲
 └─ direct PUT/GET ───┘  via pre-signed URL (through the same front-end)

Background: scrubber · repair · GC & compaction · lifecycle / tiering · cross-region replicator
```

| Component | Role | Notes |
|---|---|---|
| Front-end / API | S3-compatible HTTP API, auth, request signing, streaming bodies, checksum verification | Stateless; scale horizontally. Never buffer whole objects in memory |
| Metadata service | Maps `(bucket, key, version)` to size, checksum, and data location; serves LIST | The hard part. Needs ordered keys for prefix listing and strong consistency per key |
| Placement / cluster map | Decides which disks hold which chunks or fragments, across failure domains | Deterministic placement (CRUSH-style hashing) or a lookup table; must spread across racks or zones |
| Storage nodes | Store chunks or large append-only volume files on local disks | Dumb and replaceable. Each chunk carries its own checksum |
| Scrubber and repair | Read data in the background, verify checksums, rebuild missing or corrupt pieces | Repair priority by risk: objects with the fewest surviving pieces first |
| GC and compaction | Reclaim space from deleted objects, overwritten versions, abandoned uploads | Runs behind the metadata, never ahead of it |
| Lifecycle / tiering | Move objects to colder classes or expire them by age, prefix, or tag | Policy engine plus a batch mover |
| Replicator | Asynchronously copy objects to another region | Tracks lag; replicates deletes and versions according to policy |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Redundancy | Replication (3x) vs. erasure coding (e.g. 6+3, 8+4, 10+4) | Replication for small or hot objects and small clusters. EC for large, warm or cold data at scale. Many systems write replicated, then convert to EC in the background |
| Small objects | One file or chunk per object vs. pack into large volume files | Pack once you have millions of objects under about 1 MB. Per-file overhead on disks and in metadata dominates otherwise |
| Metadata partitioning | Hash by key vs. range by key | Range (or hash of bucket plus range within) so prefix LIST is a range scan. Pure hashing makes listing a scatter-gather over every shard |
| Mutability | Overwrite in place vs. immutable objects with versions | Immutable. A PUT creates a new version; the pointer flips atomically. Simplifies caching, replication, and consistency |
| Upload path | Through our app servers vs. direct to storage with pre-signed URLs | Direct for user uploads. App servers issue the URL and verify on completion |
| Multi-region | Synchronous dual write vs. asynchronous replication | Asynchronous with lag monitoring for nearly everyone. Synchronous only when a regional loss of recent writes is unacceptable and the latency is acceptable |
| Build vs. buy | Managed vs. existing open source vs. custom | Managed, then open source. Custom only when storage is the product |

## Deep dives

### Durability and placement math

Durability is the probability of not losing an object in a year. Availability is whether you can read it right now. Treat them separately.

- **Replication 3x**: 200 percent overhead, survives any two losses, repair copies one piece. Simple and fast to rebuild; expensive in disks.
- **Erasure coding k+m**: split into k data fragments plus m parity fragments, survive any m losses. 8+4 costs 50 percent overhead and survives four losses, so it beats 3x on both cost and loss tolerance. The price is repair traffic (read k fragments to rebuild one), higher small-object latency, and more CPU. Wider stripes (16+4) cut overhead further but make repair and tail latency worse.
- **Place fragments across failure domains.** 8+4 across 12 racks survives losing a whole rack. 8+4 with three fragments per rack does not survive losing two racks. Across three zones, a common layout keeps any single zone's loss within m.
- **How "eleven nines" is reasoned about.** A model combines annual drive failure rate (commonly 1 to 2 percent), time to detect and repair, and the number of simultaneous losses needed to lose data. Faster repair shrinks the window in which further failures can stack up, which is why declustered rebuild matters as much as the coding scheme. Eleven nines means an expected loss of about one object per 100 billion object-years.
- **Do not overclaim.** Those models assume independent failures. Real losses come from correlated events (a bad firmware batch, a power event, a whole zone), software bugs, operator error, and deletions that were "correct" but unwanted. No coding scheme protects against a bug that deletes metadata. State durability as a modelled figure for hardware failure, and protect against the rest with versioning, object lock, delayed GC, and an independent copy in another region or account.

### Small objects and packing

A filesystem or chunk per object costs an inode, a metadata entry, a disk seek, and allocation slack. At billions of small objects that overhead dominates.

- Pack small objects into large append-only volume files (hundreds of MB to a few GB). The metadata entry stores `(volume_id, offset, length, checksum)`. One seek per read; writes are sequential appends.
- Erasure-code or replicate whole volumes, not individual tiny objects. EC on a 4 KB object produces fragments too small to be worth the overhead.
- Deletes only mark entries dead. Space comes back through compaction: when a volume's live ratio drops below a threshold (often 50 to 70 percent), copy live objects into a new volume, update metadata, then retire the old one. Compaction competes with foreground I/O, so rate-limit it.
- GC must never reclaim data that metadata still points to. Order is: metadata says deleted, wait a grace period (protects against a delete applied by mistake or a reader holding an old pointer), then compaction physically removes it.

### Metadata, listing, and sharding

GET and PUT are point lookups. LIST with a prefix and delimiter is an ordered range scan, and it is what breaks naive designs.

- Store keys in sorted order within a bucket and shard by key range. Split hot or large ranges automatically. A distributed ordered KV or distributed SQL store (FoundationDB, TiKV, CockroachDB style) fits this shape.
- Hot prefixes concentrate load on one range. Managed stores scale per prefix partition, in the low thousands of requests per second each, and split under sustained load. Sequential keys such as timestamps at the start of the key create a moving hotspot. Put a high-cardinality component first when write rate per prefix is high.
- Delimiter listing ("folders") is synthesised by skipping over common prefixes. Deep pagination over millions of keys is slow and expensive on any store. Applications should keep their own index of what they stored and never use LIST as a query engine.
- Version history multiplies entries. A bucket with versioning and frequent overwrites can hold many times more metadata rows than live objects. Expire non-current versions by lifecycle rule.

### Write path, consistency, and multipart

A PUT streams data to storage nodes, verifies the checksum, then commits one metadata record that makes the new version visible. Until that commit, readers see the old version. After it, every reader sees the new one.

- Strong read-after-write for new objects, overwrites, deletes, and listing is now the norm for the major managed stores. Design applications to rely on it, but check any self-hosted or S3-compatible system you adopt, since some still have eventual listing or cache layers.
- The metadata commit is the linearisation point. Concurrent PUTs to the same key resolve as last committed wins. Use conditional writes (If-Match on ETag, If-None-Match for create-only) where the application needs compare-and-set; most major stores now support them.
- **Multipart upload** splits large objects into parts uploaded in parallel and retried individually, then a complete call stitches them. Parts have a minimum size (several MiB on S3) and a cap on part count (10,000 on S3), so choose part size from the maximum object size.
- **Multipart garbage.** Initiated-but-never-completed uploads keep their parts, are billed, and are invisible to normal listing. Every bucket needs a lifecycle rule that aborts incomplete uploads after a few days.
- Send a checksum with each part and the whole object (CRC32C or SHA-256) and have the store verify it. This catches corruption on the client or in transit, which server-side scrubbing cannot.

### Using a store well (application side)

- **Pre-signed URLs**: the app authenticates the user, decides the key, and returns a short-lived URL (minutes) scoped to one key, method, and ideally content type and length limits. The client uploads directly. A completion callback or bucket event tells the app to verify size and type and mark the record ready. Never trust the client's claim that the upload happened.
- **Keys are not user input.** Generate them (`tenant/yyyy/mm/uuid`) so users cannot overwrite each other's objects or guess names. Keep the original filename as metadata.
- **Serve through a CDN** for public or hot content, with signed CDN URLs or cookies for private content. Egress from the bucket is usually the largest line on the bill.
- **Lifecycle and tiering**: move objects to infrequent-access or archive classes by age or tag; expire temporary data. Check the cold class's minimum storage duration, retrieval fee, and retrieval latency (archive restores can take hours) before moving anything that might be read.
- **Protection**: versioning plus object lock (WORM) for backups and audit data; block public access by default; separate buckets or accounts for data with different retention or blast radius.
- **Multi-region**: asynchronous replication with lag metrics. Decide whether deletes replicate (protects consistency) or not (protects against accidental mass deletion). Replication is not a backup if deletes and overwrites propagate.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Disk or node lost | Reduced redundancy for affected objects | Automatic repair prioritised by remaining redundancy, declustered rebuild, alert on repair backlog |
| Rack, power, or zone lost | Many simultaneous losses | Placement across failure domains so one domain is never more than m fragments |
| Silent bit rot | Corrupt object served or replicated | Per-chunk checksums verified on read, periodic scrubbing, rebuild from healthy pieces |
| Metadata shard unavailable | Objects in that range unreadable even though data is intact | Replicated metadata with consensus, automatic failover, metadata backups tested by restore |
| GC bug or wrong lifecycle rule | Mass deletion | Grace period before physical delete, versioning, object lock, independent copy, dry-run lifecycle changes |
| Hot prefix | Throttling (503 Slow Down) on one key range | High-cardinality key prefixes, client backoff with jitter, CDN for hot reads |
| Abandoned multipart uploads | Invisible storage growth and cost | Lifecycle rule to abort incomplete uploads, metric on incomplete upload bytes |
| Leaked pre-signed URL or public bucket | Data exposure | Short expiry, narrow scope, block public access by default, access logs and alerts |
| Region outage | Reads and writes unavailable; recent writes may be lost | Cross-region replication with measured lag, documented RPO, failover runbook exercised |

## Review checklist

- [ ] The decision to build rather than use a managed or existing store is written down with the reason.
- [ ] Object size distribution is known, and small objects are packed or kept out of the store.
- [ ] Redundancy scheme and placement survive the loss of a whole failure domain (rack or zone).
- [ ] Durability claims are stated as modelled hardware durability, with versioning, object lock, or an independent copy covering bugs and human error.
- [ ] Checksums are verified end to end: at upload, on every read, and by background scrubbing.
- [ ] Metadata supports prefix listing without scanning every shard, and applications do not use LIST as a query engine.
- [ ] Every bucket has lifecycle rules for incomplete multipart uploads and non-current versions.
- [ ] User uploads go direct with short-lived, narrowly scoped pre-signed URLs, and the app verifies completion.
- [ ] Keys are generated server-side with a high-cardinality prefix where write rate is high.
- [ ] GC has a grace period and can be paused; deletes are recoverable for a defined window.
- [ ] Cross-region replication lag is monitored and the RPO is stated.

**Red flags:** writing a custom blob store for a product that is not storage; one file per object at billions of tiny objects; "eleven nines" quoted with no versioning or second copy; hash-partitioned metadata with a product that lists folders; proxying large uploads through app servers; no abort rule for multipart uploads; replication described as backup while deletes replicate; LIST used to find a user's files.

## Related

- `chapter-15-design-google-drive.md`: file sync and sharing built on top of a blob store.
- `chapter-14-design-youtube.md`: large media upload, transcoding, and CDN delivery.
- `chapter-06-design-key-value-store.md`: replication, quorum, and versioning for the metadata layer.
- `chapter-05-design-consistent-hashing.md`: placement of chunks across nodes.
- `patterns-reliability.md`: retries with backoff and jitter for throttled requests.
- `case-search-engine.md`: indexing content stored in buckets.
