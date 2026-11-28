# How Valkey rebuilt its hash table for modern hardware

Madelyn Olson’s talk follows the redesign that shipped in Valkey 8.1. Start with a simple command, `GET FOO`. Valkey hashes `FOO` to find a bucket, checks which entry holds that exact key, and returns `BAR` if the key is still live. The redesign makes that path shorter by storing several entry pointers and their hash fingerprints in one cache line, then keeping the key and its optional expiration timestamp in the entry object. [Original InfoQ talk and transcript](https://www.infoq.com/presentations/hashtable-modern-hardware/) · [Valkey 8.1 release notes](https://valkey.io/blog/valkey-8-1-0-ga/).

## Before you start

You should be comfortable with maps, arrays, and linked lists. A *hash function* maps a key to a number. The table uses some of that number’s bits to choose a *bucket*, which is a place to store one or more entries. Two distinct keys can map to the same bucket, so the table still checks key equality. A *pointer* is a stored memory address. A key’s *time to live* (TTL) determines when it expires. Valkey can return a miss for an expired key even before a background task has reclaimed its memory.

By the end, you should be able to trace a hit and a miss, explain how embedding data changes the memory cost, compare probing with overflow buckets, and describe how resizing and testing preserve behavior that applications rely on.

## 1. Follow the pointers in the old table

The inherited table used *separate chaining*. Each bucket held a pointer to a linked list of dictionary entries. Each entry had three pointers, one to the key, one to the value object, and one to the next entry. On a 64-bit machine that makes a 24-byte dictionary entry before allocator rounding, the bucket pointer, or the objects it references. The key lived in an SDS (*simple dynamic string*), Valkey’s length-aware string representation. The value object stored metadata such as the value type and its encoding, the internal representation of that type. Small string values could already share an allocation with their value object. [Valkey’s comparison of the two table layouts](https://valkey.io/blog/new-hash-table/).

```mermaid
flowchart LR
    Q["Hash FOO"] --> B["Bucket pointer"] --> E["Dictionary entry"]
    E --> K["Key string"] --> C{"Key equals FOO?"}
    C -->|Yes| V["Read value object"] --> P["Value bytes"]
    C -->|No| N{"Next pointer present?"}
    N -->|Yes| E
    N -->|No| X["Miss"]
```

Imagine a filing cabinet where the first card gives you the address of the next card. Even if you know which drawer to open, you learn each successive address only after reading the previous card. In memory this is *pointer chasing*. A CPU cache stores recently accessed data in fixed-size *cache lines*, commonly 64 bytes on the machines considered here. If a required line is absent from the CPU caches, the processor may wait for main memory before it knows what address to read next. Two hash tables can offer the same expected lookup complexity and still make different numbers of these dependent reads.

## 2. Put the key and its expiration next to the value

Valkey first embedded the key in the old dictionary entry. In 8.1, the bucket could point directly to the server object, with the key and optional expiration timestamp stored after its fixed header. The header describes which fields are present, so the engine can calculate the key’s offset. The value pointer can lead to bytes in the same allocation for a small string or elsewhere for a larger value or another representation. The table can work with different entry types because the code using it supplies a way to retrieve a key from an entry. [Valkey 8.0 key embedding](https://valkey.io/blog/valkey-memory-efficiency-8-0/) · [Valkey 8.1 object layout](https://github.com/valkey-io/valkey/blob/8.1.0/src/object.c#L134-L243).

```mermaid
flowchart LR
    B["Bucket slot"] --> H
    subgraph O["One server-object allocation"]
        direction LR
        H["Header and value pointer"] --> T["Expiration field when present"] --> K["Key header and bytes"]
    end
    H --> V["Value bytes in this allocation or elsewhere"]
    I["Expiration index for volatile keys"] --> H
```

Think of printing the expiration date on a product label. When you pick up the product, you can read its date immediately. A separate list of dated products is still useful if your job is to find expired stock. Likewise, the normal lookup can check the timestamp on the object it found. An expiration index still references the objects of *volatile* keys, which have a TTL, so the server can find candidates for background expiration. [Valkey 8.1 expiration index and lookup code](https://github.com/valkey-io/valkey/blob/8.1.0/src/db.c).

## 3. Read fingerprints before following entry pointers

On the 64-bit layout covered in the talk, each bucket uses 64 bytes. The first 8 bytes hold a flag byte and seven one-byte fingerprints. The flag byte holds seven occupancy bits and a bit that marks a child bucket. The other 56 bytes hold seven pointers. With a child, the last pointer links to that child, leaving six entry slots in the parent. A *fingerprint* is a short secondary hash taken from bits outside those used to choose the bucket. For well-distributed bits, a different key already mapped to that bucket has about a 1-in-256 chance per occupied slot of sharing the query fingerprint. [Valkey’s bucket layout and hash split](https://valkey.io/blog/new-hash-table/).

```mermaid
flowchart TD
    H["Hash the query key"] --> B["Choose a bucket with the index bits"]
    H --> F["Take the eight fingerprint bits"]
    B --> M["Read occupied slots and stored fingerprints"]
    F --> M
    M --> C["Follow pointers for matching fingerprints"]
    C --> E{"Any full key equals the query?"}
    E -->|Yes| R["Read object and check expiration"]
    E -->|No| N{"Child bucket present?"}
    N -->|Yes| M
    N -->|No| X["Miss in this table"]
```

Imagine seven folders with colored tabs. If your folder’s tab is blue, you open only blue-tabbed folders, then check the full names. For example, suppose three occupied slots store fingerprints `12`, `A7`, and `A7` in hexadecimal. A lookup with fingerprint `A7` checks the last two keys. A lookup with `5C` can skip all three objects. An empty slot is skipped even if its stored byte happens to match. Swiss Tables use SIMD (*single instruction, multiple data*) instructions to compare several metadata bytes at once. The fingerprint saves object reads even when the comparison is implemented as a loop, as in the Kotlin exercise. [Abseil Swiss Tables design notes](https://abseil.io/about/design/swisstables) · [Valkey 8.1 table source](https://github.com/valkey-io/valkey/blob/8.1.0/src/hashtable.c).

## 4. Give a crowded bucket an overflow bucket

With *open addressing*, when a home bucket fills, later inserts probe other positions in the table in a predictable order. In Valkey’s prototype, an “ever full” bit told lookup to keep going. If an insertion had passed a full bucket earlier, deleting something from that bucket could leave a gap before an entry that was still live. With frequent expiry and deletion, old marks could make a miss walk past many sparse buckets. Clearing the marks safely would require extra bookkeeping or rebuilding the table. In the shipped design, which Olson nicknames the “Swedish table,” lookup follows child pointers from the home bucket when it needs to search overflow entries. A child is allocated separately and has the same layout. [Olson’s open-addressing discussion](https://www.infoq.com/presentations/hashtable-modern-hardware/#transcript) · [Valkey’s overflow bucket design](https://valkey.io/blog/new-hash-table/).

```mermaid
flowchart TD
    subgraph P["Probing prototype after deletions"]
        direction LR
        P0["Home bucket with ever-full flag"] --> P1["Next probe with ever-full flag"] --> P2["Later probe may hold the key"]
    end
    subgraph C["Shipped design"]
        direction LR
        C0["Home bucket with explicit child link"] --> C1["Overflow for the same home bucket"]
        CX["Another home bucket"]
    end
```

Think of an overflowing mailbox. You can spill letters into the next numbered mailbox and leave a note for the carrier, or attach an overflow box for that address. The overflow box gives the carrier a specific place to check and costs an extra trip when used. In Valkey, filling several nearby slots before taking that trip pays off when hashes spread entries well. A skewed distribution can still produce long chains. The Abseil design inspired grouped fingerprint checks. Its own implementation uses 7-bit fingerprints with control metadata and probes other groups. The seven-pointer bucket with a child link belongs to Valkey’s design. [Abseil’s probing and deletion rules](https://abseil.io/about/design/swisstables) · [Valkey’s design](https://valkey.io/blog/new-hash-table/).

## 5. Move entries in small steps and overlap memory reads

A resize changes which bucket a hash maps to. *Incremental rehashing* allocates a new table and moves entries in small steps. New entries go into the new table. A lookup may need to check both tables, and it can skip an old bucket already processed by the migration. This spreads the work over time while temporarily requiring two arrays of buckets. Imagine moving apartments room by room while people still need to find things. You use the new apartment for new arrivals and keep track of which rooms in the old apartment have already been emptied. Valkey must also keep cursor-based `SCAN` working while resizing and support sampling for commands such as `RANDOMKEY`. [Valkey’s required table operations](https://valkey.io/blog/new-hash-table/) · [Valkey 8.1 rehash and scan implementation](https://github.com/valkey-io/valkey/blob/8.1.0/src/hashtable.c).

```mermaid
flowchart LR
    S["Allocate destination table"] --> M["Move entries from an old bucket"]
    M --> I["Advance migration cursor"]
    I -->|More buckets remain| M
    I -->|Migration complete| F["Release old bucket array"]
    W["Insert a new key"] --> D["Write to destination table"]
    R["Look up an existing key"] --> L["Check old bucket if pending and destination if needed"]
```

In the fork-based snapshot workflow Olson describes, the parent server and the snapshot child initially share physical memory pages. A page is a larger unit of memory managed by the operating system. When the parent writes to a shared page, *copy-on-write* gives it a private copy so the child keeps seeing the snapshot. Rehashing can dirty many pages by moving existing entries, so pausing it during the snapshot can limit that extra memory cost. [Olson’s discussion of fork-based snapshots](https://www.infoq.com/presentations/hashtable-modern-hardware/#transcript).

*Prefetching* asks the CPU to bring a line into cache before the program needs it. For a batch of independent requests, Valkey can start loading the bucket for one key, work on other requests, then return to read the bucket and prefetch a candidate object. The object address still depends on the bucket contents. Think of asking for several book carts at once, then requesting a specific book as soon as its cart arrives. Overlap gives the memory reads time to finish while the CPU does other work. [Valkey 8.1 incremental lookup state machine](https://github.com/valkey-io/valkey/blob/8.1.0/src/hashtable.c#L1440-L1527).

```mermaid
sequenceDiagram
    participant A as Lookup A
    participant B as Lookup B
    participant C as CPU cache
    A->>C: Prefetch A's home bucket
    B->>C: Prefetch B's home bucket
    A->>C: Read A's bucket and prefetch candidate object
    B->>C: Read B's bucket and prefetch candidate object
    A->>C: Read object and verify the key
    B->>C: Read object and verify the key
```

## 6. Measure workload behavior as well as bytes

On a 64-bit machine, three 8-byte pointers minus one byte of fingerprint suggests about 23 bytes saved per entry in a simplified accounting. That arithmetic omits occupancy bits, empty slots, overflow links, and allocation rounding. Jemalloc, the memory allocator used in the talk, groups requests into allocation *size classes*. A smaller object can still occupy the same amount of space if both sizes fall in the same class. Söderqvist reports roughly 20 bytes saved per key-value pair and roughly 30 with expiration in the Valkey 8.1 comparison. Olson reports about 20–25% lower memory use across much of her tested range of 16- to 512-byte values. In the ElastiCache fleet Olson describes, an average key was about 16 bytes, which gives a sense of why saving a few pointers matters. The percentage savings depend on the payload and workload. [Valkey 8.1 memory measurements](https://valkey.io/blog/new-hash-table/) · [Olson’s workload and benchmark discussion](https://www.infoq.com/presentations/hashtable-modern-hardware/#transcript).

Think of testing a delivery route. Timing a single stop shows where a driver waits. Running the full route shows how traffic and unloading change the number of deliveries per hour. The team’s *microbenchmarks* isolated table behavior and included hits, misses, and data sets large enough to exercise more than the smallest CPU cache. *Macrobenchmarks* ran whole-server workloads and measured throughput, or operations completed per second. Their flame graph, a visualization of sampled call stacks, showed how much time the server spent on I/O and how compiler inlining grouped lookup work under one function. Unit and integration tests, assertions about table invariants, and AddressSanitizer checks for invalid C memory accesses covered different classes of correctness errors. [Olson’s validation and profiling discussion](https://www.infoq.com/presentations/hashtable-modern-hardware/#transcript).

Two production cases show why the operation sequence matters. `SPOP` removes a randomly selected member of a set. Starting at a random bucket and walking forward gives the first occupied bucket after a gap many chances to be chosen. Repeated removals can widen that gap and increase the cost of finding the next member. Testing how often a sampler chooses each member on a fixed table misses that feedback loop. Separately, a scan prefetched a bucket two steps ahead where the code intended one step. Lookup results could stay correct while prefetch timing was off. Olson uses these examples to explain why a memory-safe language would still need workload and performance tests. [Olson’s production examples](https://www.infoq.com/presentations/hashtable-modern-hardware/#transcript).

```mermaid
flowchart LR
    A["Random start lands in an empty run"] --> B["Walk to first occupied bucket"]
    B --> C["Pop a member from that bucket"]
    C -->|Bucket becomes empty| D["The empty run grows"]
    D --> E["More starting positions fall in the run"] --> A
```

## Knowledge check

1. In the old table, which reads must wait for an address from a previous read? How could a batch of independent lookups overlap some of that waiting?
2. How does an inline timestamp affect a normal `GET`? Why does the server still keep an expiration index?
3. Two occupied slots share the query’s fingerprint. What must lookup do? How does it tell an unused slot from an occupied slot with fingerprint zero?
4. How can deleting an entry before another entry make a miss more expensive in the probing prototype? Which buckets can a miss visit in the shipped design?
5. During a resize, where do new entries go? Why might a forked snapshot make rehashing more expensive in memory?
6. Why can saving bytes in the struct produce a smaller reduction in allocated memory? What benchmark would expose `SPOP` slowing down as repeated removals create gaps?

### Kotlin exercise

Implement `put`, `get`, and `remove` in a fixed-size table with seven slots per bucket and linked overflow buckets. The teaching model uses a separate `next` field and JVM arrays. It lets you exercise the lookup rules using ordinary Kotlin objects. Use an injected hash function so the checks can force collisions without depending on the JVM’s string hash distribution.

- In `get`, check that a slot is occupied and its tag matches before comparing the full key. Continue into the next bucket if necessary.
- In `put`, find an existing key anywhere in the chain before inserting. If it is absent, use the first empty slot you saw. Allocate a child only if the entire chain is full.
- In `remove`, clear the matching slot by setting it to `null`. An earlier empty slot does not end a search. Keeping empty children is sufficient for this exercise.

Save these two Kotlin blocks together as `BucketMap.kt`. After filling in the methods, run `kotlinc BucketMap.kt -include-runtime -d bucket-map.jar` followed by `java -jar bucket-map.jar`. The checks run to completion without printing anything when they pass.

```kotlin
class BucketMap(bucketCount: Int, private val hash: (String) -> Long) {
    private data class Entry(val key: String, var value: String)

    private class Bucket {
        val entries = arrayOfNulls<Entry>(7)
        val tags = ByteArray(7)
        var next: Bucket? = null
    }

    init {
        require(bucketCount > 0 && (bucketCount and (bucketCount - 1)) == 0)
    }

    private val buckets = Array(bucketCount) { Bucket() }

    private fun home(hashValue: Long): Bucket =
        buckets[hashValue.toInt() and (buckets.size - 1)]

    private fun fingerprint(hashValue: Long): Byte =
        (hashValue ushr 56).toByte()

    fun put(key: String, value: String): Unit = TODO("Update or insert")

    fun get(key: String): String? = TODO("Find by fingerprint and full key")

    fun remove(key: String): Boolean = TODO("Clear the matching slot")
}
```

```kotlin
fun main() {
    val table = BucketMap(bucketCount = 4) { key ->
        when (key) {
            "different-tag" -> 0x4200_0000_0000_0000L
            "different-bucket" -> 1L
            else -> 0L
        }
    }

    check(table.get("missing") == null)
    check(!table.remove("missing"))
    repeat(8) { index -> table.put("k$index", "value$index") }
    repeat(8) { index -> check(table.get("k$index") == "value$index") }
    check(table.get("same-tag-miss") == null)
    check(table.get("different-tag") == null)

    check(table.remove("k0"))
    table.put("k7", "updated")
    check(table.get("k7") == "updated")
    check(table.remove("k7"))
    check(table.get("k7") == null)
    check(!table.remove("k7"))

    table.put("different-tag", "fingerprint match")
    table.put("different-bucket", "another home bucket")
    check(table.get("different-tag") == "fingerprint match")
    check(table.get("different-bucket") == "another home bucket")
    check(table.get("k0") == null)
    check(table.get("k1") == "value1")
}
```

For a follow-up, start a resize after inserting eight keys. Move one home bucket per explicit `rehashStep()` call. Interleave a lookup, an update, and a removal before completing the move. Compare the visible contents after each step with a Kotlin `MutableMap`. If you want to measure the fingerprint’s effect in this model, count full-key comparisons on hits and misses. The count measures the algorithmic work even when JVM allocation and cache behavior differ from the C implementation.
