# Magma and high-density storage in Couchbase

Sarath Lakshman and colleagues presented Magma in PVLDB in 2022. It is the storage engine that persists documents on a Couchbase node. The paper asks how a node can keep accepting writes when its dataset is roughly 100 times larger than its storage-engine memory budget. [Read the paper](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf).

Suppose a service repeatedly saves the state of millions of game accounts. Each new version can be appended to disk quickly. The hard part comes later, when the node must reclaim old versions while continuing to serve reads and writes. Magma stores compact lookup entries in one structure and full documents in another. When it discovers an old version during an index merge, it records that version's sequence number. A cleaner can then scan those numbers alongside the documents and skip the matches.

## Prerequisites and learning objectives

You should know Kotlin lists and maps and be comfortable with key-value APIs like `get(key)` and `put(key, value)`. A **storage engine** implements those operations against persistent storage. A **mutation** is an insert, update, or delete. A **point lookup** asks for one specific key.

By the end, you should be able to:

- Explain where write, read, and space amplification come from in Couchstore and Magma.
- Trace a write, a point lookup, and a change feed through Magma's storage structures.
- Use a sorted delete list to clean a segment and explain the checkpoint ordering that protects that list.
- Explain what asynchronous reads improve and interpret the paper's benchmark results in context.

## 1. Why a small update can cause a lot of I/O

**Data density** is how much data a node holds. At a 100:1 data-to-memory ratio, most of that data is on disk and even index pages may fall out of cache. **I/O** means input and output, here reads and writes to storage. Sequential I/O visits neighboring data. Random I/O jumps to different locations.

| Metric | How to read it |
| --- | --- |
| Write amplification | Disk bytes written divided by logical bytes submitted. Writing 4 MB to persist 1 MB of updates is 4× amplification. |
| Read amplification | Physical disk reads per logical read. Three disk reads to fetch one document give 3× for that lookup. |
| Space amplification | Bytes stored divided by logical data size. Keeping 150 GB on disk for a 100 GB dataset gives 1.5×. |

Couchstore uses **copy-on-write B+ trees**. A B+ tree routes a lookup through pages of sorted keys to a leaf. With copy-on-write, changing a leaf appends its replacement. Its parent needs a new pointer, so that page is copied too, up to the root. Think of filing a corrected page in a binder and reprinting every index card that points to a moved page. A scattered batch of writes may touch many mostly uncached leaf pages, so even an append-only engine can incur random reads before it writes. [Paper §§1–2.2 and Figure 2](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=2).

```mermaid
flowchart TD
    U["Update a key"] --> R["Read the path to its leaf"]
    R --> L["Append the revised leaf page"]
    L --> P["Append revised parent pages up to the root"]
    P --> S["Old pages occupy space until compaction"]
```

Couchstore periodically reclaims space through **compaction**, a rewrite that discards obsolete versions. It rewrites the entire file for a logical partition, or vBucket, by copying live data from a **snapshot**, a point-in-time view, then replaying changes that arrived during the copy. Larger files increase the copying and catch-up work. Magma makes one or more log segments the unit of data cleanup. [Paper §§2.2 and 3.1](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=3).

## 2. Sort the lookup entries and append the documents

A **log-structured merge tree** (LSM tree) groups index updates in memory and flushes them to an immutable sorted file called an **SSTable**. The first disk level, L0, can have overlapping key ranges. In deeper levels, each key falls in at most one SSTable per level. **Compaction** merges overlapping sorted runs, keeps the relevant newer entries, and reduces the number of files a read may need to check. Think of sorting several trays of new index cards and merging them into existing drawers. Every merge may rewrite cards that were already sorted. Magma limits the bytes that go through those merges. [Paper §§2.3 and 3.3](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=4).

Magma keeps two orderings. The **key index** is an LSM tree with entries such as `account:A → (seqno 3, size 100)`. The **segmented data log** holds the documents in sequence-number order. A **sequence number** (`seqno`) increases with each mutation in a vBucket. It acts like a parcel's tracking number. The key index tells you which number to look for, and the log locates the parcel even if cleaning moved it to a new file. [Paper §§3.2–3.5 and Figures 4–5](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=5).

```mermaid
flowchart TD
    W["Mutation with key, seqno, and document"] --> C["Active write cache"]
    W --> A["Append to write-ahead log and fsync"]
    A --> OK["Acknowledge durable write"]
    C --> F["Freeze full cache and flush in background"]
    F --> K["Key-sorted SSTable at L0"]
    K --> M["Merge key entries into deeper levels"]
    F --> D["Append documents to the tail segment in seqno order"]
    D --> I["Index data block locations by seqno"]
```

The **write-ahead log** (WAL) lets the engine recover mutations that are still buffered in memory. The write call acknowledges success after `fsync` confirms that the WAL write was synchronized to storage. The active write cache accepts new writes while the frozen cache flushes. Magma uses **skiplists**, sorted structures with links that skip ahead during a search, to access buffered mutations by key and by sequence number. [Paper §§3.2 and 3.4.2](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=6).

Each data segment has a small B+ tree mapping sequence numbers to block locations. As new sequence numbers arrive in order, inserts advance along the tree's right edge. The writer can keep the last page of each level in memory. This is why a B+ tree is a good fit here even though Couchstore's arbitrary-key writes face page rewrite costs. Magma also compresses groups of records in blocks with LZ4 and discusses using Zstandard to recompress older segments. [Paper §3.5](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=6).

## 3. Read by key or stream by sequence number

The Couchbase Data Service hashes each key to a **vBucket**, a logical partition, and keeps a cache of frequently used documents. On a cache miss, Magma checks its write cache and then its disk index. A **Bloom filter** can rule an SSTable out cheaply. A positive answer means the key might be present and the engine must check. An **index block cache** keeps recently used index pages from both disk structures. A **tombstone** records that a key was deleted, so a read encountering the latest tombstone returns absence even if an older value is still on disk. [Paper §§2.1 and 3.2–3.4](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=5).

```mermaid
sequenceDiagram
    participant DS as Couchbase Data Service
    participant WC as Magma write cache
    participant KI as Key LSM index
    participant DL as Segmented data log
    DS->>WC: Get account A after document cache miss
    WC-->>DS: No buffered version
    DS->>KI: Find latest entry for account A
    Note over KI: Check table ranges, Bloom filters, and cached index pages
    KI-->>DS: Live entry at seqno 3
    DS->>DL: Fetch seqno 3
    Note over DL: Select segment by range and use its local B+ tree
    DL-->>DS: Document for seqno 3
```

A **change feed** is a stream of mutations over a sequence-number range. It resembles reading a numbered ledger from a bookmark. Magma seeks to the first relevant block, scans log segments in order, and continues into the sequence-ordered write cache if the requested range reaches buffered mutations. Its merge iterator can skip versions already recorded in the delete list. Couchbase replication, secondary indexes, and analytics consume changes via the Database Change Protocol (DCP). Since obsolete versions can be reclaimed, the segmented log's retained contents can change over time. [Paper §§2.1, 3.4.3 and 4](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=6).

```mermaid
flowchart LR
    R["Requested seqno range"] --> S["Seek to the first matching block"]
    S --> D["Scan disk segments in seqno order"]
    X["Sorted delete-list entries"] --> D
    D --> C["Continue into seqno-ordered write cache if needed"]
    C --> O["Emit changes in seqno order"]
```

## 4. Clean segments with a sorted delete list

A new version makes the previous version logically stale as soon as reads can see the update. Magma's background path records that old version for cleaning later. When key-index compaction merges duplicates for a key, it already sees which versions it is discarding. A callback passes each discarded version's sequence number and size to a second LSM tree, the **delete list**. Each logical entry contains an 8-byte sequence number and 4-byte size before storage overhead. The cleaner uses the sum of the represented document bytes to estimate garbage. Magma also tracks stale B+ tree page space in segment metadata and includes it when estimating fragmentation. [Paper §4 and Figure 6](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=7).

Imagine sorting a stack of old numbered receipts alongside a cancellation list. Compare the next receipt and the next cancellation. If the cancellation is earlier, advance the cancellation list. If the numbers match, discard the receipt and advance both. Otherwise, copy the receipt and advance the receipt stack. This **streaming merge** needs a forward pass over each sorted input. A cleaner that checked every receipt against a separate directory could spend much of its time on random index reads. That is the trade-off the paper draws with WiscKey, which also separates keys from values and stores direct offsets in its key index. [Paper §§3.3 and 4](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=7).

```mermaid
flowchart TD
    K["Key-index merge discards obsolete versions"] --> D["Persist stale seqnos and sizes in delete-list LSM"]
    D --> E["Estimate fragmented bytes and choose candidate segments"]
    D --> L["Read delete-list entries overlapping the chosen ranges"]
    E --> S["Read candidate documents in seqno order"]
    L --> M["Merge the two ordered streams"]
    S --> M
    M --> X["Skip matching seqnos"]
    M --> C["Copy surviving documents and rebuild segment index"]
    C --> R["Replace the cleaned segments"]
```

For example, one sealed segment holds four 100-byte documents. It contains `1:A`, `2:B`, `3:A`, and `4:C`. Version 3 replaces version 1. A later segment contains a delete for B at sequence number 5. Once the key-index merge records `(1, 100)` and `(2, 100)`, the cleaner can copy only versions 3 and 4. The surviving sequence numbers stay the same, so `A → 3` still works after the rewrite.

Here the estimated fragmentation is 200 ÷ 400 = 50%, ignoring index and file overhead. The simple space-amplification ratio before the rewrite is 400 ÷ 200 = 2×. Choosing segments with more garbage usually means copying fewer live bytes per byte reclaimed. A lower fragmentation threshold can reclaim space sooner and increase the amount of rewriting. The paper describes a 50% default and uses 30% for the relevant microbenchmarks. The threshold is a trigger. Real peak space can be higher because stale-version discovery can lag and both files can coexist while a rewrite finishes. [Paper §§4 and 9.2.1–9.2.3 and Figure 7](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=8).

## 5. Recover writes and cleanup metadata after a crash

A **checkpoint** records the live SSTables and segment files, a consistent tail offset for the log, and the WAL offset already represented by that snapshot. Recovery opens the files named by the latest checkpoint and replays later WAL mutations into the write cache. Think of saving an inventory with a bookmark in the incoming order ledger. On restart, you resume at the bookmark. [Paper §5](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=8).

A key-index compaction creates two persistent effects. It removes redundant key entries and produces delete-list entries for their old document versions. If a crash leaves the new key-index state durable first, a later merge may never see the removed entries again. Their log records can then escape cleanup. Magma persists the delete-list snapshot metadata before the key-index snapshot metadata. If it crashes between those steps, recovery can rerun the key-index compaction. Reinserting a stale sequence number is **idempotent**, meaning repeating it has the same logical effect as doing it once. [Paper §5](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=8).

```mermaid
flowchart TD
    M["Key-index merge finds obsolete entries"] --> D["Persist delete-list snapshot metadata"]
    D --> K["Persist key-index snapshot metadata"]
    D -->|"Crash before next step"| A["Recovery uses earlier key-index state"]
    A --> R["Rerun the merge and regenerate stale seqnos"]
    R --> I["Duplicate delete-list entries collapse by seqno"]
```

## 6. Overlap reads and account for Couchbase integration

A blocking reader thread normally waits for a disk read to finish before issuing another. With **asynchronous I/O**, a thread can submit several reads and resume each when it completes. **Queue depth** is the number of requests outstanding. A **coroutine** is a computation that can pause while waiting and resume later. Think of issuing several pickup tickets while earlier orders are still being prepared. Magma uses coroutines with Linux asynchronous I/O to keep more requests in flight on NVMe SSDs, fast solid-state drives attached over PCIe. The read path for one key still has dependencies. A batch provides independent lookups whose waits can overlap. [Paper §§6 and 9.2.4](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=8).

```mermaid
sequenceDiagram
    participant T as One reader thread
    participant Q as SSD request queue
    T->>Q: Submit next block read for key A
    T->>Q: Submit next block read for key B
    Q-->>T: B completes first
    Note over T: Resume B and continue its lookup
    Q-->>T: A completes later
    Note over T: Resume A and continue its lookup
```

In the paper's Couchbase integration, several vBuckets share a WAL within a storage shard. A vBucket has one writer at a time and may have multiple readers. Document expiration, also called **time to live** (TTL), is evaluated during key-index compaction. Per-SSTable **histograms**, counts of expirations grouped into time intervals, let Magma target tables with many expired documents. Accurate item counts require checking whether a write creates a key or updates an existing one. When that option is enabled, Magma can reuse the lookup to report an old sequence number immediately. [Paper §7](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=9).

The authors proposed two follow-ups. Large writes could persist directly to the data log and replay from it in recovery, saving the WAL copy. A key-index entry could cache a physical segment and block location, with a fallback to sequence-number lookup after compaction moves the data. [Paper §8](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=9).

## 7. Read the benchmark in context

The engine microbenchmarks used about 100 GB of data, with 100 million items and 1,024-byte values. Magma and RocksDB had 1 GB memory quotas. Couchstore received 10 GB for load and update tests and 1 GB for reads. Magma and RocksDB used direct I/O, bypassing the operating system's page cache and using their own block caches. Couchstore used buffered I/O through the OS page cache. The tests also used different compression implementations. [Paper §§9.1–9.2.1](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=9).

| Workload | Reported result | What explains it |
| --- | --- | --- |
| Load unique keys | Magma delivered 2.78× RocksDB's throughput and 21× Couchstore's throughput. RocksDB's write amplification was 3.2× Magma's. | The delete list stayed empty, and Magma's merges rewrote only index entries. |
| Two update rounds | Magma's throughput relative to RocksDB went from 1.77× to 1.25×. In round one, peak space amplification was 1.93× for Magma, 2.00× for RocksDB, and 3.05× for Couchstore. | By round two, existing fragmentation triggered cleaning earlier. More compaction and write stalls, pauses imposed while the engine catches up, reduced Magma's throughput. |
| Random point reads | Disk reads per logical read were 1.79 for Magma, 2.18 for RocksDB, and 3.70 for Couchstore. RocksDB still had slightly higher throughput than synchronous Magma. | Disk I/O counts and throughput measure different costs. The authors attribute the latter result to Magma's higher CPU use. |
| Asynchronous point reads | At 32 reader threads, asynchronous Magma delivered 2.92× its synchronous throughput. Eight asynchronous threads roughly matched 32 synchronous threads. | The configured batch size and queue depth were 32, letting each reader overlap waits. |

The value-size sweep held dataset size at 100 GB and varied values from 512 bytes to 64 KB. Magma's update write amplification fell from 4.3× to 2.8× as values grew. The test also had fewer keys as values grew, which reduced the index footprint. In the full Couchbase tests, the authors used the Yahoo! Cloud Serving Benchmark (YCSB), a suite of read and write mixes. They loaded roughly 1 TB of records with a 10 GB Couchbase quota. Magma's largest advantage was in update-heavy workloads, especially with item counts disabled. Read-heavy workloads were closer under the tested Zipfian distribution, which sends a disproportionate share of requests to a small set of keys. [Paper §§9.2.2–9.3, Figures 8–14, and Table 2](https://www.vldb.org/pvldb/vol15/p3496-lakshman.pdf#page=10).

## Kotlin knowledge check

Implement the following interface for a single vBucket in memory. Represent each log segment as a list and the key index as a map of version metadata. Assign consecutive sequence numbers starting at 1, and use `null` for a tombstone. Seal segment 0 when it has four records, then start segment 1. Model key-index compaction by reducing each key's metadata to its newest entry and adding every discarded version to a sorted map keyed by sequence number. Use UTF-8 payload bytes for the size calculation and treat tombstones as zero-byte records in this exercise.

Make `get` resolve the newest sequence number through the key index. Have `compactSegment` accept a sealed segment, merge its sorted records with the delete list's entries for the segment's sequence range, and keep the surviving sequence numbers. Remove the delete-list entries consumed by that rewrite. Implement `changeFeed` with inclusive bounds and skip versions already on the delete list. Keep the newest tombstone visible in the feed. Each stale sequence number should contribute its size once across repeated key-index compactions. Run `verifyMagma` with a fresh instance of your implementation.

```kotlin
data class Change(val seqno: Long, val key: String, val value: String?)

interface MiniMagma {
    fun write(key: String, value: String?): Long
    fun get(key: String): String?
    fun compactKeyIndex()
    fun staleBytes(segmentId: Int): Int
    fun compactSegment(segmentId: Int)
    fun segmentSeqnos(segmentId: Int): List<Long>
    fun changeFeed(from: Long, through: Long): List<Change>
}

fun verifyMagma(store: MiniMagma) {
    val oldA = "a".repeat(100)
    val newA = "A".repeat(100)
    val b = "b".repeat(100)
    val c = "c".repeat(100)

    check(store.write("A", oldA) == 1L)
    check(store.write("B", b) == 2L)
    check(store.write("A", newA) == 3L)
    check(store.write("C", c) == 4L)
    check(store.write("B", null) == 5L)
    check(store.write("D", "d") == 6L)

    check(store.get("A") == newA)
    check(store.get("B") == null)
    check(store.get("missing") == null)
    check(store.segmentSeqnos(0) == listOf(1L, 2L, 3L, 4L))
    check(store.staleBytes(0) == 0)

    store.compactKeyIndex()
    store.compactKeyIndex()
    check(store.staleBytes(0) == 200)

    val expected = listOf(
        Change(3L, "A", newA),
        Change(4L, "C", c),
        Change(5L, "B", null),
    )
    check(store.changeFeed(2L, 5L) == expected)

    store.compactSegment(0)
    check(store.segmentSeqnos(0) == listOf(3L, 4L))
    check(store.staleBytes(0) == 0)
    check(store.get("A") == newA)
    check(store.get("C") == c)
    check(store.get("B") == null)
    check(store.changeFeed(2L, 5L) == expected)
}
```

1. Which bytes get rewritten during a Couchstore update, a Magma key-index merge, and a Magma segment rewrite?
2. Why does `get("A")` return version 3 as soon as it is written while sequence number 1 still occupies space? What order does the change feed use?
3. How many payload bytes does cleaning segment 0 rewrite and reclaim? How would increasing the threshold change when the cleaner runs?
4. If the process crashes after persisting the delete-list snapshot but before persisting the key-index snapshot, what can be regenerated? What is lost if you reverse that order?
5. How can asynchronous reads raise throughput while keeping the number of disk reads per lookup roughly the same? What makes the full Couchbase benchmark different from the engine-only microbenchmark?
