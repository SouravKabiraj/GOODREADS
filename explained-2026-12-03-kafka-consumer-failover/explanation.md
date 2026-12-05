# How Agoda moves Kafka consumers between data centers

When a data center fails, a Kafka consumer needs two things at the standby site: the records it still has to process and a bookmark telling it where to resume. MirrorMaker 2 can copy the records and translate the bookmark to the standby cluster’s numbering. Agoda extended it so the bookmark can also travel back when the original site recovers. The consuming service runs in one site at a time, even though producers can write in both. [Original article by Pattarapon Kittisrisawai, Agoda Engineering, June 25, 2025](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0)

## Before you start

You should be comfortable with queues, persistent state, and basic Kotlin. A Kafka **producer** appends records to a named **topic**. Each topic is split into **partitions**, each of which is an ordered log. Kafka servers, called **brokers**, host the partitions. A **consumer group** is a set of processes that share the work of reading partitions within a cluster. Each group can store a **committed offset** for each topic partition. It is the position the group should resume from, usually the offset of the next record it needs to process. A consumer’s current read position can advance before the group commits it. [Apache Kafka’s consumer API guide](https://kafka.apache.org/42/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

After working through the lesson, you should be able to:

1. Explain why copying records leaves a second problem, moving the consumer’s saved position.
2. Compare a stretched Kafka cluster with separate clusters connected by MirrorMaker 2.
3. Translate an offset in both directions and identify when the result can be wrong.
4. Trace failover and failback and explain how an equality check stops a simple update loop.
5. Explain how local producers, consumer ownership, and monitoring fit together across two or more sites.

## 1. Replicate the log and move the bookmark

In **active-passive consumption**, the group reads from its primary site while the secondary site is on standby. **Failover** moves consumption to the secondary site after an outage. **Failback** returns it to the primary. Consider a reading group that uses two editions of a book. The pages are numbered differently, so the standby reader needs both a copy of the book and the page number for the same passage in that edition. Kafka offsets work like page numbers within a particular copy of a partition. Matching group IDs in separate clusters still have separate committed positions. See “Active-Passive Consumption Across Data Centers.” [Agoda’s article](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0) · [Kafka consumer groups and positions](https://kafka.apache.org/42/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

```mermaid
flowchart LR
    P["Producer"] --> A["Cluster A partition"]
    A -->|Copy records| B["Cluster B partition"]
    A --> C["Active group in A"]
    C -->|Commit next position| X["Saved position in A"]
    X -->|Translate position| Y["Saved position in B"]
    B --> R["Group starts in B after failover"]
    Y --> R
```

*Figure 1. The standby needs the replicated partition and a translated starting position.*

Suppose `booking-confirmed` has offset `100` in A and `50` in B. Copying the number `100` to B would point elsewhere or fall outside the available range. With no usable commit, starting at the earliest available offset can replay work, while starting at the latest offset skips the backlog already present. Even a correctly translated *older* commit can replay work the active group performed after that commit. A handler that updates the same booking twice makes the difference visible. [Agoda’s offset-reset example](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0) · [Kafka commit and replay example](https://kafka.apache.org/42/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

## 2. Choose where the cluster boundary goes

A **stretch cluster** is one Kafka cluster whose brokers and partition replicas span sites. Rack awareness uses location identifiers to spread replicas. When another replica takes over within that cluster, the partition keeps its numbering and the group stays in the same offset system. The metadata service uses a **quorum**, a majority of voting nodes, to make decisions. Agoda considered spreading ZooKeeper voters or Kafka’s KRaft controllers across three sites so a single site loss could leave a majority. The distance and network latency between its sites made stretching the cluster impractical. Think of one library catalog shared by several branches. The catalog keeps the same numbering, and keeping it available requires enough branches to communicate. See “Stretch Cluster.” [Agoda’s article](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0)

With **MirrorMaker 2** (MM2), each cluster runs independently and records are copied along configured source-to-target flows. MM2 runs on **Kafka Connect**, Kafka’s framework for moving data. `MirrorSourceConnector` copies records and emits offset mappings. `MirrorHeartbeatConnector` emits heartbeat records that can be used to check connectivity. `MirrorCheckpointConnector` reads commits and mappings, produces translated checkpoints, and can periodically write translated group offsets to an inactive target group when `sync.group.offsets.enabled` is enabled. The Kafka **Admin client** is the API used to inspect or alter group offsets. [Apache Kafka’s MirrorMaker 2 guide](https://kafka.apache.org/35/operations/geo-replication-cross-cluster-data-mirroring/) · [MirrorMaker configuration reference](https://kafka.apache.org/40/configuration/mirrormaker-configs/)

```mermaid
flowchart TB
    subgraph ST["Stretch cluster"]
        direction LR
        SA["Replica in A"] --- SL["One partition and group offset system"] --- SB["Replica in B"]
    end
    subgraph IN["Separate clusters"]
        direction LR
        IA["Partition and group offsets in A"] -->|Directional mirroring| IB["Partition and group offsets in B"]
        IA -->|Saved position| M["Translate with offset mappings"] -->|Target position| IB
    end
```

*Figure 2. A stretch cluster shares a numbering system. Separate clusters need a translation between their positions.*

Separate clusters resemble two libraries with independent catalogs and a courier moving copies between them. The courier can work in either direction, but a delivery receipt for a copy and a reader’s bookmark are different pieces of information. Kafka documents configuring both `A → B` and `B → A` data flows. Agoda’s failback problem was carrying B’s progress on **A-origin records** back to A’s original topic. That requires using the correspondence for the original `A → B` mirror in reverse. See “Other Limitations” and “Synchronizing Consumer Group Offsets.” [Agoda’s article](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0) · [Kafka’s bidirectional replication example](https://kafka.apache.org/35/operations/geo-replication-cross-cluster-data-mirroring/#example-activeactive-high-availability-deployment)

## 3. Translate a committed position with an OffsetSync record

An **OffsetSync** records where the same mirrored event landed. The record identifies its source topic and partition and stores an upstream and downstream offset. MM2 stores these records in an internal offset-syncs topic. The connector can place that topic on the source or target cluster. Think of a page cross-reference between editions. If the same passage starts on page `100` in one edition and page `50` in the other, subtracting `50` from nearby page numbers works while both editions advance at the same rate. An insert or omission between the reference and the desired page changes the answer. See “How MirrorMaker 2 Synchronizes Offsets Under the Hood.” [Agoda’s article](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0) · [Kafka’s offset-sync topic configuration](https://kafka.apache.org/40/configuration/mirrormaker-configs/#offset-syncs-topic-location)

Agoda uses the latest mapping for the relevant partition as an **anchor**. For an `A → B` mirror, calculate `delta = upstream - downstream`. Moving a commit from A to B subtracts `delta`. Moving a commit from B’s mirror back to A’s original topic adds it. The article’s anchor `100 → 50` gives a delta of `50`. A commit of `123` in A translates to `73` in B. If the consumer later reaches and commits `123` in B, that *new* position translates to `173` in A. Immediately translating B’s original `73` back with the same anchor would give A’s `123`. See “Offset Translation Challenges and Our Solution.” [Agoda’s worked example](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0)

```mermaid
flowchart LR
    A["Latest anchor for this mirror: A 100 maps to B 50"] --> F["Delta = 50"]
    F --> X["A commits 123"] -->|Subtract 50| Y["B starts at 73"]
    Y -->|Group processes more records in B| Z["B later commits 123"]
    Z -->|Add 50| W["A starts at 173"]
```

*Figure 3. Failback translates where the group got to in B. The calculation assumes the same offset difference still holds.*

Consider this teaching example where A has a gap and B has a contiguous copy of the remaining records:

| Event | Offset in A | Offset in B |
| --- | ---: | ---: |
| Booking received | 100 | 50 |
| Booking confirmed | 104 | 51 |
| Receipt sent | 105 | 52 |
| Stay updated | 106 | 53 |
| Stay completed | 107 | 54 |

If `100 → 50` is the only available anchor, A’s commit of `104` translates to `54`, although the next event is at `51` in B. Starting at `54` skips three events even though the calculated position exists. A mapping that lands too early can replay events. Kafka offsets can contain gaps, and sparse mappings leave room for translation error. [Kafka’s offset semantics](https://kafka.apache.org/42/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) · [Kafka’s issue on precise translation for sparse mappings](https://issues.apache.org/jira/browse/KAFKA-16364)

Kafka’s upgrade notes describe a conservative translation introduced in Kafka 3.5.0 and 3.4.1 that can choose an earlier resume position to avoid skipping records during failover. That can increase **consumer lag**, the distance in offsets from the group’s committed position to the end of the partition, and replay more work. Agoda observed roughly twice the source group lag in the target cluster under the MM2 behavior it evaluated. It chose simpler arithmetic for predictability, with accuracy depending on how the two logs advance. [Apache Kafka’s upgrade notes](https://kafka.apache.org/39/getting-started/upgrade/) · [Greg Harris’s talk on translation guarantees](https://current.confluent.io/2024-sessions/mirrormaker-2s-offset-translation-isnt-exactly-once-and-thats-okay) · [Agoda’s comparison](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0)

## 4. Keep the standby position ready while either site consumes

Agoda extended `MirrorSourceConnector` and deployed a dedicated synchronization service in both clusters. The design exchanges committed group offsets and makes the relevant OffsetSync records available to the services. Commits can be retrieved through the Admin client or from `__consumer_offsets`, Kafka’s internal topic for group metadata and commits. While A consumes, the service in B prepares B’s offsets. Once B consumes, the service in A can use B’s commits and the original A-to-B anchor to prepare A for failback. See “Core Approach,” “Architecture Overview,” and “Synchronizing Consumer Group Offsets.” [Agoda’s article](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0)

```mermaid
sequenceDiagram
    participant A as Kafka in A
    participant M as A to B mirror
    participant B as Kafka in B
    participant SB as Sync service in B
    participant SA as Sync service in A
    M->>B: Mirror A-origin record and make its mapping available
    Note over A: Consumer group in A is active
    A-->>SB: Replicated A commit for original partition
    SB->>B: Write translated B commit when it differs
    Note over A,B: Consumption moves from A to B
    Note over B: Group resumes from B's saved position
    B-->>SA: Replicated B commit for mirrored partition
    SA->>A: Reverse-translate with original mapping and write when different
    Note over A,B: Consumption can return to A after it recovers
```

*Figure 4. This sequence follows one A-origin partition and its saved positions across both handoffs. The arrows show logical data flow.*

1. When MM2 copies A-origin records, the original and mirrored offsets supply the forward and reverse mapping.
2. B’s service takes a commit made by the active group in A, translates it into B’s coordinate system, and writes the standby commit when needed.
3. On failover, the group starts reading in B. As it processes records, it commits new positions in B’s numbering.
4. When A can receive updates again, its service translates B’s progress back into the original partition’s numbering. A can resume from its prepared position when consumption returns.

Think of two shifts sharing a translated checklist. The incoming shift can pick up where the outgoing shift stopped, provided somebody decides who is on duty. With independent Kafka clusters, each cluster manages its own group membership. Deploying a group with the same ID in both places can therefore leave both consuming. Agoda states the single-active-site requirement. Its article leaves the coordination protocol open, including how the old consumer is prevented from continuing during a network partition, where sites have lost contact but could both still be running. [Agoda’s requirements and architecture](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0) · [Kafka consumer group behavior](https://kafka.apache.org/42/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

After a synchronization write, the mirrored commit can come back to the originating service. An equality check, applied **after translation**, lets the service skip the write when both positions already agree. Imagine two clerks copying a status between ledgers. Once the translated entry is already present, the second clerk can put down the pen. The same-value check stops redundant echoes. Stale or reordered commits, changing mappings, and simultaneous activity need separate handling. [Agoda’s cyclic synchronization example](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0)

```mermaid
flowchart LR
    C["Commit arrives from peer"] --> T["Translate to destination numbering"]
    T --> E{"Equals destination commit?"}
    E -->|Yes| S["Skip write"]
    E -->|No| W["Write destination commit"]
    W -.-> P["Peer may observe the write as a commit"]
    P --> R["Peer translates it back and checks equality"]
```

*Figure 5. With a stable mapping and unchanged peer position, the return path ends in a no-op.*

## 5. Let producers stay local and watch both kinds of lag

Imagine two offices that each accept mail while one processing team handles the combined inbox. Moving that team changes who reads the inbox. The local mail drop-offs can stay where they are. In Agoda’s two-site example, producers write locally at A and B, and the active site reads its original topic and the mirrored topic from the other site. A cluster alias, such as `B` in `B.bookings`, identifies a remote topic’s origin under MM2’s default naming convention. Each mirrored partition has its own mapping and group position. [Agoda’s two-cluster architecture](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0) · [Apache Kafka’s remote-topic naming and replication flows](https://kafka.apache.org/35/operations/geo-replication-cross-cluster-data-mirroring/)

```mermaid
flowchart LR
    subgraph A["Site A"]
        direction TB
        PA["Local producer A"] --> LA["bookings"]
        LA --> CA["Consumer group active in A"]
        RA["B.bookings"] --> CA
    end
    subgraph B["Site B"]
        direction TB
        PB["Local producer B"] --> LB["bookings"]
        LB -.-> CB["Standby group in B"]
        RB["A.bookings"] -.-> CB
    end
    LA -->|Mirror A origin| RB
    LB -->|Mirror B origin| RA
```

*Figure 6. Both sites accept producer writes. Dashed arrows indicate what the group in B would read after promotion.*

With a third site, decide which topics and commits can reach each candidate consumer site. In a teaching topology where A-origin records travel `A → B → C`, a position for those records in C depends on the mapping for each hop. A direct `A → C` path would use its own mapping. Think of mail forwarded through two offices. Each office has its own tracking number, and the two receipts let you follow the same package through both hops. Agoda describes flexible replication directions for additional clusters. Path choice, handling of multiple routes to one destination, and ownership during a multi-site outage remain deployment decisions. See “Expanding the Use Case for Three or More Clusters.” [Agoda’s article](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0) · [Kafka’s forwarding and multi-cluster examples](https://kafka.apache.org/35/operations/geo-replication-cross-cluster-data-mirroring/)

```mermaid
flowchart LR
    A["A-origin partition in A"] -->|A to B mapping| B["Mirror in B"]
    B -->|B to C mapping| C["Forwarded mirror in C"]
    A -.->|Optional direct mirror with its own mapping| D["Direct mirror in C"]
```

*Figure 7. The selected data path determines which mappings translate a position. The diagram shows alternatives for one origin.*

Agoda uses **Grafana**, a dashboarding tool, to track failures, data replication delays, and offset synchronization. Think of tracking when a courier last delivered pages and when the clerk last updated the bookmark. One can be current while the other falls behind. In an outage, a stale standby commit can cause replay even when the data is current. A fresh translated commit still needs the required records to be available at the standby. In production, Agoda was continuing to refine onboarding, dashboards, and alerting when the article was published. See “Small Mention About Monitoring” and “Looking Ahead.” [Agoda’s article](https://medium.com/agoda-engineering/how-agoda-handles-kafka-consumer-failover-across-data-centers-a3edbacef6d0)

```mermaid
flowchart TB
    D["Record replication"] --> G["Grafana"]
    O["Group offset synchronization"] --> G
    S["Connector and service health"] --> G
    G --> Q["Check whether both the records and resume position are ready"]
```

*Figure 8. Record replication and offset synchronization are separate signals during recovery.*

## Knowledge check

1. A standby holds all the records, but its group commit is missing. What could happen if it starts at the earliest available offset? What if it starts at the latest?
2. Why does a stretch cluster avoid cross-cluster offset translation? Which constraint made it unattractive for Agoda, and what does each MM2 connector contribute in the separate-cluster model?
3. An anchor maps A `200` to B `160`. Where does A’s commit of `220` translate in B? If B later commits `195`, where would A resume? What could break the calculation even if both results are within range?
4. A owns consumption and writes a commit that the synchronization service applies in B. What stops the same position from being written back to A? What ensures there is only one active site?
5. An A-origin topic reaches C through B. Which mappings do you need? If C’s mirrored records are current but the group commit is stale, what might happen at promotion?

### Kotlin exercise

Implement an in-memory decision function for one group and one mirrored partition. It takes a commit and an optional OffsetSync anchor. It returns the translated position only when a standby write should occur. Apply the range and activity checks as rules of this teaching model. All offsets supplied by the caller are between `0` and `1_000_000`.

```kotlin
enum class Direction { TO_MIRROR, TO_ORIGINAL }

data class OffsetSync(val upstream: Long, val downstream: Long)

fun offsetToWrite(
    direction: Direction,
    peerCommit: Long,
    anchor: OffsetSync?,
    targetCommit: Long?,
    targetLogStart: Long,
    targetLogEnd: Long,
    targetGroupActive: Boolean,
): Long? = TODO("Return the offset to write, or null to leave it unchanged")
```

Use the same A-to-B anchor for both directions. Return `null` when the anchor is absent, the target group is active, the translation equals the existing target commit, or the position falls outside `targetLogStart..targetLogEnd`. `targetLogEnd` is the offset immediately after the last record, so it is a valid position for waiting for future records. A `null` target commit means the group has no saved position. The range check tests whether a position is usable in the model. The gap example above shows why it cannot establish that the position points to the intended event.

Paste the scaffold and these checks into `OffsetSyncExercise.kt`. Fill in the function and run `kotlinc OffsetSyncExercise.kt -include-runtime -d offset-sync.jar` followed by `java -jar offset-sync.jar`. Passing checks produce no output.

```kotlin
fun main() {
    val anchor = OffsetSync(upstream = 100, downstream = 50)

    // Prepare failover to B, then failback after the group progresses in B.
    check(offsetToWrite(Direction.TO_MIRROR, 123, anchor, 70, 50, 150, false) == 73L)
    check(offsetToWrite(Direction.TO_ORIGINAL, 123, anchor, 123, 100, 200, false) == 173L)

    // An echo of B's initial standby commit matches A's existing position.
    check(offsetToWrite(Direction.TO_ORIGINAL, 73, anchor, 123, 100, 200, false) == null)

    // A missing mapping, an active target, and an out-of-range offset each skip the write.
    check(offsetToWrite(Direction.TO_MIRROR, 123, null, 70, 50, 150, false) == null)
    check(offsetToWrite(Direction.TO_MIRROR, 123, anchor, 70, 50, 150, true) == null)
    check(offsetToWrite(Direction.TO_MIRROR, 123, anchor, null, 50, 72, false) == null)
    check(offsetToWrite(Direction.TO_MIRROR, 123, anchor, null, 74, 150, false) == null)

    // The next append position is usable, including when no commit exists yet.
    check(offsetToWrite(Direction.TO_MIRROR, 123, anchor, null, 50, 73, false) == 73L)
}
```
