# MonetDB/X100 and vectorized query execution

Peter Boncz, Marcin Zukowski, and Niels Nes presented *MonetDB/X100: Hyper-Pipelining Query Execution* at CIDR 2005. [Read the original paper](https://www.cidrdb.org/cidr2005/papers/P19.pdf).

Imagine a sales report that filters millions of shipments, computes a discounted price for each qualifying shipment, and returns a few totals. The arithmetic is simple. Much of the cost can come from invoking that arithmetic on each row or from writing millions of intermediate results to memory. X100 pulls a small batch of rows at a time, stores each field in its own array, and runs tight loops over those arrays. A downstream operator can use each batch while its data is still likely to be in CPU cache, the fast memory close to the processor.

## Prerequisites and learning objectives

You should be comfortable with arrays and loops in Kotlin and with SQL `WHERE`, `GROUP BY`, and `SUM`. A *query plan* is a tree of processing steps called *operators*. A scan reads data, a selection filters rows, a projection computes or chooses columns, and an aggregation combines rows into results such as one total per group.

After working through the lesson, you should be able to:

- Explain how loop pipelining and fewer function calls can improve CPU throughput.
- Distinguish the amount of data an operator processes per call from how the table is stored.
- Trace a selection vector through a batch and implement a batch filter, calculation, and grouped sum in Kotlin.
- Explain when to fuse arithmetic, which aggregation strategy fits a given input, and how column storage handles updates.
- Use the working-set size to reason about batch sizing and interpret the paper's timings in context.

## 1. Independent work keeps the CPU busy

A CPU can overlap stages of different instructions. A *superscalar* CPU can also start multiple independent instructions in one cycle. *Latency* is how long one operation takes to produce a result. *Throughput* is how much work finishes per unit of time. *Instructions per cycle* (IPC) measures one aspect of throughput. A higher IPC can still accompany more total work if the engine runs extra instructions per row.

Think of a kitchen with several stations. Order 0 cannot be packed until its meal is ready, but other cooks can start orders 1 and 2 while order 0 is cooking. In a simple array loop, calculating `a[i] + b[i]` and storing it has dependencies within position `i`. Work at different positions is independent when the arrays do not overlap in a way that changes future reads. *Loop pipelining* schedules work from different iterations so those dependencies leave fewer idle slots.

```mermaid
flowchart LR
    L0["Load inputs for row 0"] --> C0["Add row 0"] --> W0["Store row 0"]
    L1["Load inputs for row 1"] --> C1["Add row 1"] --> W1["Store row 1"]
    L2["Load inputs for row 2"] --> C2["Add row 2"] --> W2["Store row 2"]
```

*Each chain has an ordering constraint. The three chains can overlap when the memory accesses are independent.*

A filter introduces another cost. CPUs may predict which direction a branch will take and start work on that path. A wrong guess discards speculative work. In the paper's randomized filter test, the AthlonMP branch version slowed most near 50% *selectivity*, the fraction of rows that pass. A rewrite using arithmetic on the predicate produced steadier performance. The Itanium2 compiler could use hardware *predication*, which controls whether an instruction takes effect using a condition. The outcome pattern, compiler, and CPU all affect these results. [Paper §2 and Figure 2](https://www.cidrdb.org/cidr2005/papers/P19.pdf#page=3).

## 2. One row, one full column, or one batch

In the Volcano iterator model, a parent operator requests data from its child with a call such as `next()`. A conventional row-at-a-time implementation returns one *tuple*, or row, per call. X100 keeps this pull interface and changes the unit of work. Each call can deliver several column arrays covering the same slice of rows. X100 calls each such array a *vector*. This execution model can benefit from ordinary compiled loops. *SIMD*, which applies one CPU instruction to multiple values, is a separate hardware capability.

Think of processing forms at a desk. Handing over one form at a time adds a handoff for each form. Copying a field from every form into one giant spreadsheet spreads work across fewer handoffs, but leaves large intermediate files to read back. A tray of forms lets the next person work through many values before sending for another tray. The metaphor maps to execution granularity. The forms could have been filed by row or by field before reaching the desk.

| Model studied in the paper | Unit of work | Main trade-off |
| --- | --- | --- |
| Row-at-a-time Volcano implementation | One row per operator call | Streams intermediate data. The interpreter can repeatedly dispatch expressions and locate fields for each row. |
| MonetDB/MIL | A full column per primitive call | Gives the compiler long, regular loops. Each expression can materialize a full result column, meaning it writes the values into a buffer for later use. |
| MonetDB/X100 | Aligned column vectors for one batch | Spreads dispatch over many rows and limits the lifetime and size of most expression intermediates to a batch. |

```mermaid
flowchart LR
    subgraph ROWS["Row at a time"]
        R["One row"] --> RE["Interpret expressions"] --> RR["One row result"]
    end
    subgraph COLS["Whole column at a time"]
        C["All input values"] --> CE["Run one expression loop"] --> CR["Store full result column"]
    end
    subgraph BATCHES["X100"]
        B["One batch of column vectors"] --> BE["Run expression loops"] --> BR["Pass batch to next operator"]
    end
```

*The rows, whole columns, and vectors shown here are units of execution. The storage layout is a separate property.*

MIL is MonetDB's column algebra, a set of operations over columns. It represents a column as a *Binary Association Table* (BAT) of object identifiers and values. If identifiers equal consecutive array positions, the engine can store just the values. For Query 1, MIL built full arithmetic intermediates and used positional joins to assemble columns for the rows that passed the filter. X100 can keep passing the positions of matching rows through the current batch. Query 1 makes the costs visible because it scans roughly six million shipment rows at scale factor 1, keeps about 98%, and produces four groups without a join. [Paper §§3–4 and Tables 2–3](https://www.cidrdb.org/cidr2005/papers/P19.pdf#page=4).

## 3. Follow a batch through Query 1

The paper's simplified plan sums `extended_price × (1 − discount)` by return flag for shipments before September 3, 1998. Think of marking lines on a worksheet. A note that says “use lines 1 and 3” lets everyone refer to the same lines on every sheet. In X100, the note is a *selection vector*, an array of zero-based positions within the current batch. Every column must use the same position for the same row.

```mermaid
sequenceDiagram
    participant A as Aggregate
    participant P as Project
    participant F as Select
    participant S as Scan
    loop One pull per input batch
        A->>P: next batch
        P->>F: next batch
        F->>S: next batch
        S-->>F: Ship dates, flags, discounts, and prices
        F-->>P: Columns and matching positions
        P-->>A: Flags, discounted prices, and matching positions
        Note over A: Update totals for selected positions
    end
    A->>P: next batch
    P->>F: next batch
    F->>S: next batch
    S-->>F: End of input
    F-->>P: End of input
    P-->>A: End of input
    Note over A: Group totals are ready
```

*Requests move toward the scan. Data moves toward the aggregate. Group state survives between batches.*

1. **Scan** reads only the four needed columns. Suppose one batch contains the four rows below. For simpler arithmetic, this teaching example uses integer ship days and prices in cents.
2. **Select** tests `shipDay <= 10` and writes `[1, 3]` into the selection vector. The source columns stay in their original order.
3. **Project** computes discounted prices at batch positions 1 and 3. It writes `900` at position 1 and `500` at position 3. Other slots may hold values left by previous batches and are outside the selection.
4. **Aggregate** reads the flag and the computed price at those same positions, adding 900 cents to `A` and 500 to `B`. The operation repeats for each batch until the scan is exhausted.

| Position in batch | Ship day | Flag | Price in cents | Discount |
| ---: | ---: | :---: | ---: | ---: |
| 0 | 12 | B | 2,000 | 0% |
| 1 | 8 | A | 1,200 | 25% |
| 2 | 14 | B | 600 | 0% |
| 3 | 9 | B | 500 | 0% |

Keeping the position list avoids copying every selected input column. It adds an indexed access to downstream loops. X100 primitives can also use a dense loop over consecutive positions when the whole input vector is active. In the full Query 1 plan, X100 groups by two fields, reuses the discounted price in the charge calculation, and derives averages from group sums and counts. The printed C baseline in Figure 4 uses `1 − tax` for the charge, while Figures 3 and 9 use `1 + tax`. Use Figures 3 and 9 when reading the query's charge formula. [Paper §4.1.1 and Figures 3, 4, 6, and 9](https://www.cidrdb.org/cidr2005/papers/P19.pdf#page=8).

## 4. Typed loops and fused expressions

A *primitive* is the small routine that does a particular operation on arrays, such as adding two floating-point vectors. Column buffers let it work with known types and array positions. It has no need to decode the surrounding row layout. X100 generated C routines from source patterns and requested signatures, such as addition of a constant and a column. This also let extensions supply source patterns for their own data types. C's `restrict` qualifier gave the compiler information about which memory accesses could overlap.

Think of two workers filling trays of parts. One worker can fill a tray with `1 − discount` values and pass it to the worker who multiplies each value by the price. One worker can also do both steps together and keep the intermediate value in hand. Fusing an expression into one loop creates the opportunity to keep its intermediate in a CPU *register*, a small storage location inside the processor. This cuts some array loads and stores. A separately computed intermediate can still be valuable when several later expressions reuse it.

```mermaid
flowchart LR
    subgraph SEPARATE["Two primitives"]
        D["Discount"] --> S["Subtract from one"] --> T["Write factor vector"]
        T --> M["Read factors and multiply by price"] --> O["Write output vector"]
    end
    subgraph FUSED["One compound primitive"]
        I["Discount and price"] --> F["Subtract and multiply in one loop"] --> U["Write output vector"]
    end
```

*Both loops produce a discounted-price vector. The compound primitive can avoid writing a separate factor vector.*

The Kotlin example below illustrates a fused projection over selected positions. A *basis point* is one hundredth of a percentage point, so `2_500` represents 25%. The input arrays span the table, `base` is the batch's starting row, and `out` is batch-local. The multiplication uses `Long`, and division rounds down to whole cents for the example's nonnegative values. The original X100 routines are generated C. The paper describes build-time generation and leaves optimizer-driven runtime generation as future work. [Paper §4.2](https://www.cidrdb.org/cidr2005/papers/P19.pdf#page=9).

```kotlin
fun writeDiscountedPrices(
    base: Int,
    pricesCents: IntArray,
    discountBasisPoints: IntArray,
    selectedPositions: IntArray,
    selectedCount: Int,
    out: LongArray,
) {
    for (index in 0 until selectedCount) {
        val position = selectedPositions[index]
        val row = base + position
        val remaining = 10_000 - discountBasisPoints[row]
        out[position] = pricesCents[row].toLong() * remaining / 10_000
    }
}
```

## 5. Choose the aggregation and lookup strategy

Think of tallying votes. If all ballots for one candidate arrive together, finish that tally when the candidate changes. If candidates have a few known numeric codes, give each code a numbered compartment. If arbitrary names arrive in any order, keep a lookup from name to tally.

```mermaid
flowchart TD
    G{"Does each group arrive contiguously?"}
    G -->|Yes| O["Ordered aggregation: finish a group when the key changes"]
    G -->|No| D{"Can keys address a small, known range of slots?"}
    D -->|Yes| A["Direct aggregation: use the key to find an array slot"]
    D -->|No| H["Hash aggregation: look up the key in a hash table"]
```

*X100's three aggregation modes exploit different properties of the incoming group keys.*

A *hash table* maps keys to slots using a function of each key and resolves cases where keys share a slot. The simplified Figure 6 shows hash aggregation. The measured full Query 1 run used direct aggregation for the small domain formed by its two character columns. With repeated updates to the same group, the aggregate still has a dependency between updates to that group's running total.

Dense positions also help with joins. A *foreign key* denotes a row in another table. A *join index* can record matching row IDs so that the engine can fetch values by position. The prototype used `Fetch1Join` or `FetchNJoin` where a suitable index existed. Its fallback was to try pairs in a nested loop and apply the join predicate. Its join trees were *left-deep*, with each join combining an incoming stream with a table on the right. [Paper §4.1.2 and Table 5](https://www.cidrdb.org/cidr2005/papers/P19.pdf#page=8).

## 6. Store columns for reads and record changes separately

Storing columns separately saves input bandwidth when a query reads many rows and only a few fields. The trade-off is that an update can touch multiple column blocks. Think of a printed catalog with corrections on a separate sheet. To read the current catalog, cross out old entries named on the sheet and add the new ones. Periodically reprint the catalog with the corrections applied.

```mermaid
flowchart LR
    B["Read-only base columns"] --> V["Visible rows"]
    D["Deleted row IDs"] -->|Suppress base rows| V
    I["Inserted rows in delta columns"] -->|Add rows| V
    U["Update to a row"] --> D
    U --> I
    V -->|Periodic reorganization| N["New base columns"]
```

*The update design in Figure 8 records a deletion and an insertion, then periodically incorporates the changes into the base.*

The *delta* structures hold changes since the last reorganization. The base can use dictionary encoding, where compact integer codes refer to values in a lookup table. For example, `Fetch1Join` can use a ship-mode code directly as the lookup table's row position. For nearly sorted columns, X100 also describes a coarse *summary index*. At sampled row positions it records a running maximum from the start of the column and a running minimum from the end. A filter such as `shipDay >= 10` can skip a prefix whose maximum is below 10, then test the remaining rows. The small, unindexed delta must also be read. The paper's proposed ColumnBM buffer manager, which handles blocks moving between disk and memory, was still under development. [Paper §§4 and 4.3, Figures 5 and 8](https://www.cidrdb.org/cidr2005/papers/P19.pdf#page=10).

## 7. Read the measurements and size the batch

Think of the tray again. A tiny tray means frequent trips. An oversized tray forces you to move items off the desk and bring them back. The relevant size is the *working set*, all the data the active work needs quick access to. Roughly estimate the bytes in all live input, output, and scratch vectors, plus the selection list and operator state. Then measure with the actual query and data distribution.

```mermaid
flowchart LR
    S["Very small batches"] --> D["More dispatches per row and shorter loops"]
    M["Batches that fit the active cache"] --> R["Fewer dispatches and reuse of intermediates"]
    L["Batches larger than the active cache"] --> T["More intermediate traffic through slower memory"]
```

*Figure 10 shows the resulting fall and rise in execution time as vector size increases in the Query 1 experiment.*

X100 defaulted to 1,024 values per vector. The paper estimates just over 40 bytes per input row across the vectors in Query 1. That is about 40 KiB at 1,024 rows and 320 KiB at 8,192 rows before allowing for other state. The tested query ran well across roughly 128 to 8,192 rows on the two machines in the paper. At much larger sizes, X100 started to resemble whole-column execution as intermediates spilled out of CPU cache. [Paper §5.1.1 and Figure 10](https://www.cidrdb.org/cidr2005/papers/P19.pdf#page=12).

| Query 1 engine or baseline | AthlonMP, scale factor 1 |
| --- | ---: |
| MySQL 4.1 | 26.6 s |
| MonetDB/MIL | 3.72 s |
| MonetDB/X100 | 0.50 s |
| Hand-coded C function | 0.22 s |

*Selected elapsed times from Tables 1 and 4. X100 was about 7.4× faster than MIL on this test and took about 2.3× the time of the query-specific C function.*

The authors used `gprof`, a function-level profiler, for the MySQL breakdown, and hardware performance counters for X100's primitive-level trace. The latter reported about 2.2 cycles per row for one multiplication loop on Itanium2. The reported 7.5 GB/s for that loop counts bytes processed by the operator, much of it in cache. For the larger experiment, *scale factor 100* labels a nominal 100 GB benchmark dataset. Each X100 query's needed data fit in the test server's 12 GB of RAM and the reported runs incurred no disk I/O. The X100 plans were hand-translated into its algebra, and the published DB2 comparison used a different machine, four CPUs, and timings that included I/O. [Paper §§3.1 and 5, Tables 1, 4, and 5](https://www.cidrdb.org/cidr2005/papers/P19.pdf#page=11).

Other work discussed in the paper batched selected operations in DB2 or buffered several row-at-a-time calls to keep operator instructions in cache. X100 batches across its operators and gives the inner routines arrays they can loop over directly. The authors left more vectorized operators, an SQL front end with statistics-based plan selection, and disk-streaming performance for further work. [Paper §§6–7](https://www.cidrdb.org/cidr2005/papers/P19.pdf#page=12).

## Knowledge check

1. Why can an array addition loop keep a CPU busier than a separate interpreter call for each addition? What input pattern made prediction hard in the paper's filter test?
2. Which expense does MIL remove from the per-row execution model, and which new expense becomes prominent? How does X100 change both?
3. If a batch starts at global row 24 and the filter returns positions `[1, 3]`, which global rows are read and which scratch slots should projection write? What happens if aggregation scans every scratch slot?
4. Which intermediate does a fused discounted-price loop avoid? When might an engine keep the intermediate available for reuse?
5. Which aggregation mode fits contiguous runs of equal keys, a compact range of integer keys in random order, or arbitrary strings in random order? What does a join index let a fetch join skip?
6. In the proposed storage scheme, what does updating one base row add to the delta structures? How can a compact code retrieve an original value?
7. Why can performance deteriorate at both ends of the vector-size range? What experimental conditions limit what you can conclude from the DB2 comparison?

### Kotlin exercise

Implement `discountedTotals(shipDays, returnFlags, pricesCents, discountBasisPoints, maxShipDay, batchSize): Map<Char, Long>` for a simplified Query 1. Filter by ship day, compute each qualified row's discounted price, and return a map from flag to total in cents. Use equal-length primitive arrays. Assume nonnegative prices, discounts in `0..10_000`, totals that fit in `Long`, and a positive batch size. The upper ship-day bound is inclusive.

```kotlin
val shipDays = intArrayOf(12, 8, 14, 9, 7, 15, 10)
val returnFlags = charArrayOf('B', 'A', 'B', 'B', 'A', 'A', 'B')
val pricesCents = intArrayOf(2_000, 1_200, 600, 500, 1_000, 200, 1_500)
val discountBasisPoints = intArrayOf(0, 2_500, 0, 0, 1_000, 0, 2_000)
val maxShipDay = 10
val batchSize = 4
val expected = mapOf('A' to 1_800L, 'B' to 1_700L)
```

- Split the input into consecutive batches. Fill a reusable `IntArray` with matching batch-local positions and track how many entries are valid. The sample batches should yield `[1, 3]` and `[0, 2]`.
- Project into a reusable `LongArray` bounded by `batchSize`. The example projection above is available to reuse. Compute each price as `priceCents × (10_000 − discountBasisPoints) ÷ 10_000`, rounding down before adding to the group total.
- Use the selection positions for both projection and aggregation. Group totals must persist across batches. Use only the valid part of the selection array, including after a batch with no matches.
- Check the expected map for batch sizes `1`, `3`, `4`, and `8`. Empty input and an input with no matching rows should both return an empty map. A matching row priced at 199 cents with a 50% discount contributes 99 cents. A matching row with a 100% discount still creates a group with a zero total if it is that group's only row.
