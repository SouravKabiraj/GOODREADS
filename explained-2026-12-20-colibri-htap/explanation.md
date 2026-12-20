# Colibri and the storage engine behind real-time analytics

Tobias Schmidt, Dominik Durner, Viktor Leis, and Thomas Neumann. *Two Birds With One Stone: Designing a Hybrid Cloud Storage Engine for HTAP*, PVLDB 17(11), pp. 3290–3303, 2024. [Paper](https://www.vldb.org/pvldb/vol17/p3290-schmidt.pdf) · [Authors’ benchmark artifact](https://github.com/umbra-db/colibri-vldb2024)

Imagine a retailer that needs to update an individual order and calculate today’s sales from the same database. **Online transaction processing (OLTP)** handles small requests such as looking up an order and correcting its total. **Online analytical processing (OLAP)** answers questions that read many rows, often using just a few columns. **Hybrid transactional and analytical processing (HTAP)** runs both workloads against the same logical data. A separate warehouse commonly gets its data through an extract, transform, and load (ETL) pipeline, so its reports are only as fresh as the pipeline.

Colibri keeps recently changed records in mutable pages and most historical records in compressed, immutable column files. One table can contain both. A transaction can update one order cheaply, and an analytical query can read historical totals without fetching every field of every order. The hard parts are finding individual records in either layout, moving records safely, and reading enough data concurrently to use the available storage bandwidth. [Paper §§1–3, pp. 3290–3293](https://www.vldb.org/pvldb/vol17/p3290-schmidt.pdf#page=1)

## Prerequisites and learning objectives

You’ll need basic SQL, a working understanding of transactions and commits, and Kotlin collections for the exercise. By the end, you should be able to:

- Explain how the two layouts change the amount of data a report must read, and trace a lookup through the indexes.
- Predict what happens when a row is inserted, updated, deleted, or cooled, including what an older snapshot can see.
- Explain why bulk loads can write far less to the recovery log.
- Trace a scan from block pruning to aggregation and explain which optimizations help on object storage.
- Interpret the benchmark trade-offs and implement the row lifecycle in a small Kotlin model.

## 1. Give each part of the table the right layout

Think of an order desk with editable order slips and an archive where each field is filed separately. You can correct a slip quickly. To total historical sales, you can pull just the archive’s amount records. The analogy is about what you must fetch. Colibri’s hot pages actually use **PAX** (partition attributes across), which keeps each field in its own array *within the page*. Fetching that page still brings every field with it. In the cold layout, compressed columns can be fetched individually.

That matters when a query such as `SUM(total)` scans a table bigger than the **buffer pool**, the database’s in-memory cache. **Read amplification** here means fetching more bytes than the query needs. When the relevant pages already fit in memory, avoiding disk reads contributes less to the speedup. [Paper §§4.1, 4.6, 6.2, pp. 3293–3296 and 3298–3300](https://www.vldb.org/pvldb/vol17/p3290-schmidt.pdf#page=4)

*An order report combines amounts from uncompressed hot pages and selected columns from cold blocks.*

```mermaid
flowchart LR
    Q["SUM of order totals"] --> H["Hot pages: fetch pages, read total arrays"]
    Q --> C["Cold blocks: fetch total columns"]
    H --> S["Combine partial sums"]
    C --> S
```

## 2. Keep both layouts reachable through a single record tree

A book index gives you a page number, and a shelf directory tells you where that page’s volume is. Similarly, a **secondary index** maps a logical key such as order 42 to an internal row ID, and the table’s **B+ tree**, a sorted index whose leaf entries hold block descriptors, finds the appropriate block. New physical rows get increasing IDs, so the newest inserts go at the right edge. A block is keyed by its smallest row ID. The example below uses row ID 900 to emphasize that order 42 can keep its business key when it gets a new physical row.

The lookup locates the block by binary search in the leaf. It then reads a hot page or extracts the needed values at a position in the cold block. Colibri uses optimistic latches, short-lived synchronization that checks for concurrent changes, to reduce contention on shared structures. A cold cache miss can still incur storage latency. The index saves the scan, while the encoding makes it cheap to decode a value once the relevant bytes are available. [Paper §§4.1, 4.9, 4.11, 5.1, pp. 3294 and 3296–3297](https://www.vldb.org/pvldb/vol17/p3290-schmidt.pdf#page=5)

*Two index lookups route an order lookup to the appropriate storage format.*

```mermaid
flowchart LR
    K["Find order 42"] --> I["Secondary index: order 42 maps to row ID 900"]
    I --> T["Record B+ tree: find the block for row ID 900"]
    T --> H["Hot: read the row from a page"]
    T --> C["Cold: extract values at the row position"]
```

## 3. Cool quiet data and bring changed records back to hot storage

Think of a printed catalog with a correction sheet. You can cross out an old entry and issue a new one while preserving the printed page for someone who needs the earlier edition. In Colibri, a small insert appends to a hot page. A hot update changes the record in place and retains its previous version. A cold update records a deletion in a **bitset**, which stores one deletion flag per row position, and appends the replacement with a new row ID. A cold delete sets the flag without appending a replacement. The compressed file stays immutable.

**Multi-version concurrency control (MVCC)** lets a transaction read a **snapshot**, the version of the data visible to it when it started. Umbra tracks older versions and visibility changes in in-memory version chains. If an old report started before the correction committed, it can still see the original row. A newer report sees the replacement once. The bitset and the transaction’s visibility rules work together.

Cooling uses the last modification of a B+ tree leaf. Colibri schedules background compression when the change is globally visible and the leaf has gone over ten seconds without a modification. This is the paper’s tested compromise. Cooling too early makes repeated updates more expensive. Cooling too late leaves more uncompressed pages for scans. Background maintenance also merges sparse blocks and reclaims deleted data once earlier snapshots no longer need it. [Paper §§4.2–4.5 and 4.7, pp. 3294–3296, including Table 2](https://www.vldb.org/pvldb/vol17/p3290-schmidt.pdf#page=5)

*Cooling preserves a row’s logical identity. Updating a cold row retires the old physical version and appends a new one.*

```mermaid
flowchart TD
    A["Small insert"] --> H["Hot row in mutable page"]
    H -->|"Update in place and retain prior version"| H
    H -->|"Leaf quiet and last change globally visible"| C["Cold row in immutable column block"]
    C -->|"Cold update"| D["Record deletion for old row position"]
    D -->|"Append replacement with new row ID"| H
    C -->|"Cold delete"| X["Record deletion with no replacement"]
    D --> G["Old version eligible for later cleanup"]
    X --> G
```

## 4. Make immutable bulk data durable before committing its reference

Imagine filing a sealed box and writing its shelf location into the inventory register. Recovery can use the register only if the box was put away before the entry was confirmed. The **write-ahead log (WAL)** records changes the database needs to recover. Small writes log their page changes. Large inserts can fill a block in a thread-local buffer, compress it, and write the file directly to durable storage. The tree change that references the file goes into the WAL. The bulk payload is already in the durable file. Leftover rows that fail to fill a block go through the ordinary hot-page path.

The important ordering is between durability and commit. A crash after the commit must leave both a recoverable reference and a readable payload. In Table 3’s deliberate crash-after-load experiment, before a checkpoint had recorded the load, the WAL fell from 1.28 TB in Umbra to about 1 GB in Colibri. The measured recovery fell from roughly 89 minutes to about three seconds. A checkpoint records a recovery starting point, so this comparison captures a full replay after that specific bulk load. [Paper §§4.1–4.2 and 4.8, pp. 3294 and 3296](https://www.vldb.org/pvldb/vol17/p3290-schmidt.pdf#page=7)

*Bulk insert commit depends on the durable block file and the logged tree change.*

```mermaid
flowchart TD
    B["Build a compressed block"] --> F["Write block file and ensure durability"]
    B --> W["Log the B+ tree change that references the file"]
    F --> C["Commit after both durability conditions are met"]
    W --> C
```

## 5. Prune scans early and overlap I/O with processing

Think of a kitchen that checks its shelves, orders several missing ingredients together, and keeps cooking while deliveries are in transit. The shelf check maps to the buffer pool, the deliveries to asynchronous I/O, and the cooks to parallel scan workers. Too many deliveries at once fill the kitchen, just as too many outstanding reads occupy cache space. Parallel requests improve aggregate throughput while each individual miss still incurs latency.

1. Traverse the record tree. Read hot pages on the synchronous path. For cold blocks, use summary metadata such as minimum and maximum values to skip blocks that cannot match. For example, a block with a maximum `total` of 150 cannot match `total > 200`.
2. Queue qualifying compressed blocks and check which requested columns are cached. Send cache hits straight to processing. Prepare reads for missing columns.
3. Issue reads asynchronously, so multiple requests can overlap. The authors use Linux `io_uring` and cap outstanding request bytes at 10% of the buffer pool in the prototype.
4. Process retrieved blocks in parallel. Lightweight encodings such as dictionary encoding, which substitutes compact codes for repeated values, support fast extraction and let the engine evaluate some filters against encoded values. Scan workers also apply visibility rules.

The paper also groups corresponding columns from several blocks into a **segment** so an object-store request can fetch a larger range. This reduces request count and can improve effective bandwidth. Blocks remain the unit the tree uses to locate data. [Paper §§4.6, 4.9–4.10 and 5.2, pp. 3295–3298, especially Fig. 5](https://www.vldb.org/pvldb/vol17/p3290-schmidt.pdf#page=8)

*The cold scan queues qualifying blocks up front, then overlaps preparation, retrieval, and processing across blocks.*

```mermaid
sequenceDiagram
    participant Tree as Record tree scan
    participant Cache as Request preparation and buffer pool
    participant IO as Asynchronous I/O
    participant Store as SSD or object store
    participant CPU as Scan workers
    Tree->>CPU: Scan hot pages synchronously
    Tree->>Cache: Queue qualifying cold blocks
    loop For each cold block
        alt Required columns cached
            Cache->>CPU: Pass cached columns
        else Columns missing
            Cache->>IO: Submit reads within the byte budget
            IO->>Store: Request missing column ranges
            Store-->>IO: Supply requested bytes
            IO->>CPU: Make retrieved columns available
        end
        CPU->>CPU: Apply filters and visibility rules
    end
```

## 6. Separate the cloud blueprint from what the experiments measure

A shop counter and warehouse use different infrastructure. The counter needs immediate access to current orders and a reliable receipt log. Warehouse staff can retrieve historical stock in bulk. In the proposed cloud architecture a leader executes transactions, workers can run analytics, page servers hold hot pages and indexes, log servers provide low-latency durability, and compute nodes read cold files directly from object storage. The paper focuses its implementation and evaluation on the storage engine integrated into Umbra. The cloud queries in Table 7 use one Colibri instance. The remote-logging experiment tests one part of the proposed distributed deployment. [Paper §§3, 6.1 and 6.3, pp. 3292–3293 and 3298–3301](https://www.vldb.org/pvldb/vol17/p3290-schmidt.pdf#page=4)

*The proposed deployment gives pages, logs, and bulk column files separate paths.*

```mermaid
flowchart LR
    Client["Client requests"] --> L["Leader: execute transactions"]
    L -->|"Dispatch analytical work"| W["Analytical workers"]
    L -->|"Write-ahead log"| Log["Log servers"]
    L -->|"Hot data and indexes"| Page["Page servers"]
    W -->|"Read pages as needed"| Page
    L -->|"Read or write cold files"| Obj["Object storage"]
    W -->|"Read cold files directly"| Obj
```

Three measurements show where the trade-offs appear. Think of a throughput frontier as a set of attainable counter-service and warehouse-picking rates measured together. Each plotted point comes from a particular mix of clients. The useful comparison is how many reports one engine sustains at a similar transaction rate.

| Experiment | What the authors measured | What to take from it |
| --- | --- | --- |
| TPC-C, 100 warehouses | About 300,000 transactions/s for Colibri and 325,000 for row-oriented Umbra at peak. | The hot path retains most of the transactional throughput in this write-heavy benchmark. Adding indexes, mutable pages, and in-place updates accounts for successive gains in Table 6. |
| Local TPC-H at scale factor 1000 | Geometric mean over 22 query runtimes was 15.6 s for row-oriented Umbra, 3.88 s for Colibri reading from SSD, and 2.14 s for cached Colibri. | This larger-than-memory analytics run shows the impact of layout plus the scan path. Fig. 9 tests the async scan directly and shows its larger contribution when reads miss memory. |
| Cloud TPC-H at scale factor 1000 | Cloud Colibri’s geometric mean was 1.92 s cached, 4.73 s on local disk, and 9.23 s when fetching from S3. | Parallel reads exploit available network bandwidth. Table 7 quantifies the remaining penalty of remote reads in this configuration. |

CH-benCHmark combines TPC-C transactions with analytical queries and uses a dataset that fits in memory in the reported run. HATtrick mixes scans with small updates and a read-only transaction. HyBench uses a finance workload and exposes how much index lookups help transactions. These test different aspects of HTAP. Read their results alongside the working-set size, cache conditions, and client mix. The paper’s “up to 10×” headline refers to particular combined-workload comparisons. [Paper §6, Figs. 6–9 and Tables 6–7, pp. 3298–3301](https://www.vldb.org/pvldb/vol17/p3290-schmidt.pdf#page=9)

## Alternatives and open decisions

| Approach | Trade-off discussed in the paper |
| --- | --- |
| Transactional row store plus a columnar replica | Each layout can serve its specialty and the system handles propagation. The design keeps two representations and must apply changes to the analytical copy. |
| Column store with a delta structure | Small changes can be cheap to record, but a reader may need to merge the base data and deltas. Colibri chooses delete-and-append for cold updates and makes subsequent updates cheap while the replacement stays hot. |
| SingleStore’s hot row store plus cold column store | The systems share the hot/cold idea. Colibri uses a page-based B+ tree for indexed point access and integrates with page servers in its blueprint. The paper describes SingleStore’s use of an LSM tree, which merges sorted runs over time. |
| Parquet or ORC for cold files | Open formats favor interoperability and compact storage. Colibri chooses Data Blocks because individual tuple extraction and encoded filtering matter to HTAP. Table 4 also shows the measured price in access speed for smaller Snappy-compressed Parquet files. |

The open decisions for a deployment include how long to leave pages hot, how aggressively to prefetch, and whether local SSD or remote storage makes sense for each access path. The answers depend on how often old rows change, how much data fits in cache, and the cost and throughput of the storage tier. Section 3 points to prior systems for page- and log-server designs. [Paper §§2–3, 4.4–4.5, 4.9 and 7](https://www.vldb.org/pvldb/vol17/p3290-schmidt.pdf#page=3)

## Knowledge check

1. How can reading only the totals from cold storage save I/O when a hot PAX page also stores its totals in an array?
2. What does the secondary index resolve, and what does the record B+ tree resolve?
3. If an update moves an order from cold to hot storage, which version does a report started before the commit see? Which version does a new report see?
4. What could go wrong if a bulk insert committed its tree reference before the column file was durable?
5. For a report filtering on `total > 200`, when can min/max metadata skip a block? How do extra in-flight reads improve throughput, and why cap them?
6. Why might the advantage shown in the local TPC-H experiment shrink in CH-benCHmark? What does the S3 result say about request pipelines and remote storage?

### Kotlin exercise · Build the order lifecycle

Implement a single-threaded, in-memory table with mutable hot rows and immutable cold column lists. Use a separate deletion bitset, such as `java.util.BitSet`, for cold positions. Represent business keys and physical row IDs separately. Use a map from order key to location in place of the production indexes. Treat each operation as immediately committed and make `cool()` an explicit call. These choices isolate storage behavior from concurrency and time-based maintenance.

Use these Kotlin types and operations as the interface for your implementation.

```kotlin
data class Order(val id: Int, val total: Long)

interface Orders {
    fun insert(order: Order)
    fun cool()
    fun updateTotal(id: Int, total: Long)
    fun delete(id: Int)
    fun find(id: Int): Order?
    fun sumTotals(): Long
}
```

| Run in order | Expected observation |
| --- | --- |
| Insert `Order(1, 100)` and `Order(2, 200)`, then call `cool()`. | Both rows are cold. `sumTotals()` returns `300`. |
| Run `updateTotal(1, 150)`. | The old cold position is flagged. Order 1 has a new hot physical row ID, `find(1)` returns `Order(id=1, total=150)`, and the sum is `350`. |
| Run `updateTotal(1, 175)`. | The hot physical row ID is reused and the sum is `375`. |
| Run `delete(2)`. | `find(2)` returns `null` and the sum is `175`. The original cold totals are still `[100, 200]`. |
| Call `cool()` again. | Order 1 is readable from cold storage and the sum is still `175`. Order 2 stays deleted. |

Use assertions to compare the physical row IDs and original cold payload as well as the logical query results. Also assert that `find(99)` returns `null` and that an empty table sums to `0`. Make the scan visit both layouts and ignore flagged cold positions. That catches the most instructive failure in the exercise, double-counting a cold row after its replacement becomes hot.
