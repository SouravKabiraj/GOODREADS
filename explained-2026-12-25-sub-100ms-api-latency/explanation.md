# From Fan-Out to Fast: Designing APIs Under 100 ms

**Source:** Saranya Vedagiri, “From Fan-Out to Fast: Sub-100ms API Design in Distributed Systems,” [InfoQ talk and transcript](https://www.infoq.com/presentations/sub-100ms-latency-distributed-systems/), presented at QCon London 2026. The [QCon session abstract](https://qconlondon.com/presentation/mar2026/fan-out-fast-sub-100ms-api-design-distributed-systems) describes the focus as latency budgets, safe parallelism, retry discipline, circuit breakers, caching, and trace-driven diagnosis.

## The idea in one minute

A request that looks like one arrow on an architecture diagram is often a trip through several services, caches, databases, and networks. Each hop adds time and uncertainty. A service can look fast on average while a small but important group of users hits slow outliers or timeouts.

Vedagiri’s central method is to treat latency like a route plan: set an end-to-end target, assign a share of it to each hop, then measure the actual journey. Make the critical work parallel where dependencies allow it; bound waits, retries, queues, and payloads; and decide which data can be cached or returned approximately. Traces and percentile metrics show where the milliseconds went. Keeping the system fast is an ongoing engineering practice, not a one-time code cleanup.

The “under 100 ms” number is a design target, not a promise that every request will finish in that time. You still need to define which percentile, client population, and production conditions the target covers.

## Prerequisites and learning goals

You should know the basics of HTTP APIs, service-to-service calls, caches, databases, and production metrics. No particular framework is required.

After reading, you should be able to:

1. Sketch a request path and give each stage a latency allowance.
2. Explain why fan-out, retries, thread pools, and queues affect tail latency.
3. Choose which work must finish before the response and which can happen later.
4. Make cache freshness and fallback behavior match the client’s correctness needs.
5. Use percentiles, traces, and service objectives to find and prevent regressions.

## 1. Budget the whole journey

**Analogy:** Plan a train journey with a time allowance for each leg and a little room for disruption. If one leg spends the whole allowance, the rest of the trip cannot magically make up the time.

An API’s latency budget is the end-to-end time allowance divided among its stages. A sample route is:

~~~mermaid
flowchart LR
    Client -->|edge: about 10 ms| Edge
    Edge -->|gateway: about 5 ms| Gateway
    Gateway -->|application: about 30 ms| App
    App -->|data access: measured allocation| Data
    Data -->|response, network variation, reserve| Client
~~~

*Figure 1. A budget makes every hop accountable for part of the response time.*

The numbers in the talk are starting points: the speaker suggests roughly 10 ms for the edge, 5 ms for the gateway, 30 ms for application work, and keeping 10–15 ms in reserve. A related InfoQ article gives another rough split with 40 ms for data access and 10 ms for network variation. These are examples, not universal limits. Measure your own route and make the allocations add up to the actual end-to-end target.

The budget is useful before and after implementation. Before a change, it helps answer, “What latency does this feature spend?” It also helps teams coordinate: the gateway, service, and data owners can work against one shared target. After launch, the budget tells you which hop to investigate.

**Where the time hides:** network round trips, TLS and DNS setup, waiting for a connection, serialization, large payloads, cold-cache database fallbacks, poor query shape, and downstream services. The speaker warns that splitting one capability into several tiny services may add more network travel than the extra boundaries are worth.

~~~mermaid
sequenceDiagram
    participant C as Client
    participant E as Edge
    participant G as Gateway
    participant A as API service
    participant D as Data service
    participant DB as Database
    C->>E: Request
    E->>G: Route and secure
    G->>A: Authenticate and dispatch
    A->>D: Fetch required data
    D->>DB: Query
    DB-->>D: Result
    D-->>A: Data
    A-->>G: Response object
    G-->>E: Serialize and return
    E-->>C: Response
~~~

*Figure 2. A sequence view exposes the full request and return path, including serialization.*

**Limit:** Budgets do not make a slow dependency fast. They expose overspending and force a choice: remove work, change the design, make some work optional, or revise the target with evidence.

## 2. Fan-out, tail latency, and worker capacity

**Analogy:** If one customer’s order needs three kitchen stations, the order is ready when the last required station finishes. Adding stations can shorten the wait, but only if enough workers and counter space exist.

**Fan-out** means one request calls multiple downstream services. If three independent calls each take 40 ms and you make them one after another, the downstream portion takes about 120 ms. If you can safely run them at the same time, it takes roughly as long as the slowest required call, plus orchestration overhead. The slowest branch therefore controls the response.

~~~mermaid
flowchart TD
    R[Incoming request] --> P{Can calls run independently?}
    P -->|Yes| F[Start required calls in parallel]
    P -->|No| S[Keep dependency chain sequential]
    F --> J[Join required results]
    S --> J
    J --> O[Build response]
    F --> Q{Optional enrichment?}
    Q -->|Yes| B[Run async or use fallback]
    Q -->|No| J
~~~

*Figure 3. Parallelize independent required work; move optional enrichment off the critical path.*

For an order flow, payment and inventory changes may be required before confirming success. Analytics or a confirmation email may be safe to publish asynchronously. That distinction is a product and correctness decision, not just a thread setting.

**Thread pools** are bounded groups of workers that run concurrent tasks. If the pool is too small, work waits in a queue. If it is too large, tasks compete for CPU and memory, and the downstream system may be overwhelmed. The talk gives a rule-of-thumb example: with 8 CPU cores and an I/O task that spends about 80 ms waiting for a downstream response that takes 20 ms to process, a starting estimate is 8 × (1 + 80/20) = 40 threads. Treat this as a tuning hypothesis, not a sizing law. Measure it under expected load.

Little’s Law gives another useful estimate: **concurrent work ≈ arrival rate × time in the system**. At 500 requests per second and 50 ms (0.05 seconds) of service time, that is about 25 concurrent requests. Retries and bursts can increase the real demand.

~~~mermaid
flowchart LR
    In[Incoming tasks] --> W[Worker pool]
    W -->|workers available| Run[Running tasks]
    W -->|all workers busy| Q[Bounded queue]
    Q -->|worker frees up| Run
    Q -->|queue full| R{Rejection policy}
    R -->|shed low priority or reject| Shed[Fast, explicit outcome]
~~~

*Figure 4. A pool and queue need explicit capacity and overload behavior.*

**Limit:** Async work can hide blocking calls inside a pool. A large or unbounded queue may turn overload into long waits and memory pressure. Give separate downstreams separate capacity where possible, cap queues, and define what happens when capacity is exhausted.

## 3. Retries, timeouts, breakers, and fallbacks

**Analogy:** When a train line is delayed, repeatedly sending more passengers onto the same platform does not clear the blockage. A good system limits waiting and protects unrelated routes.

A slow dependency can occupy workers and build queues even if it has not failed outright. A timeout bounds how long the caller waits. A retry can help with a brief transient problem, but retries add load and can multiply during an outage. Retry only when the operation is safe to repeat (idempotent), cap the attempt count, and keep the deadline within the request’s remaining budget. The speaker calls out retry policies that increase timeout on each attempt as particularly damaging to a low-latency path.

A **circuit breaker** stops calls to a dependency after failures or slow responses cross a threshold. It gives the dependency time to recover and prevents its backlog from spreading into callers.

~~~mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failures or slow calls cross limit
    Open --> HalfOpen: wait period ends
    HalfOpen --> Closed: trial calls succeed
    HalfOpen --> Open: trial call fails
    Open --> Degraded: reject call or use safe fallback
    Degraded --> HalfOpen: wait period ends
~~~

*Figure 5. The breaker stops repeated calls, then cautiously tests recovery.*

A **fallback** gives a useful, bounded response when full data is unavailable. For example, an item page might show a generic “popular item” message instead of waiting for an exact live count. But a checkout price may need authoritative data. The client’s needs determine whether stale, approximate, or missing information is acceptable.

**Limit:** Fallbacks must not disguise correctness failures. A stale value can be acceptable for a recommendation and unacceptable for a payment. Make this policy explicit for each field or endpoint.

## 4. Caching and data placement

**Analogy:** Keep frequently used, low-risk information on a nearby shelf. For a decision where the exact current value matters, check the authoritative ledger.

A cache avoids repeating expensive database or service work. The decision is about more than “cache or no cache”: choose the data, key, lifetime, size, and invalidation method. A multi-level design might check local memory, then a shared cache, then the database. A shorter-lived local entry can reduce repeated network calls while limiting stale data.

The talk discusses starting with a time-to-live (TTL) while learning access patterns, then considering event-based invalidation for fresher updates. It also mentions stale-while-revalidate: return a recently expired value when the client can tolerate it while refreshing in the background. Avoid bloated cache entries; a client that needs five fields should not receive thousands by default.

~~~mermaid
flowchart TD
    Req[Read request] --> L1{Fresh local value?}
    L1 -->|Yes| Return[Return value]
    L1 -->|No| L2{Shared cache hit?}
    L2 -->|Yes| Fill[Fill local cache]
    Fill --> Return
    L2 -->|No| Stale{Stale value available and allowed?}
    Stale -->|Yes| ServeStale[Return stale value and refresh async]
    Stale -->|No| Auth[Read authoritative data]
    Auth --> Write[Update caches with freshness policy]
    Write --> Return
~~~

*Figure 6. Cache tiers speed common reads; freshness rules protect correctness.*

Partitioning can also reduce hotspots by spreading reads and writes. Choose a partition key that distributes actual traffic. A key that groups all popular items or a seasonal event on one shard can make that shard the bottleneck. Regional partitioning may be required for policy or data residency, but may still need another key within each region.

**Limit:** Caching and partitioning move complexity into invalidation, consistency, uneven access, and operational tuning. A fast answer that is wrong for the client is not a successful optimization.

## 5. Measure the journey and protect the target

**Analogy:** A city map shows that traffic is bad; a trip log shows which intersection caused the delay. Metrics tell you how often the trip is late, while traces explain where the time went.

Use latency percentiles, not just averages. The median (p50) describes a typical request. p95 and p99 expose increasingly slow requests. The talk’s motivating incident is that the p95 dashboard looked healthy while one client still saw timeouts. At very high volume, a small percentage can still represent many failed requests, and client impact can vary by route.

**Tracing** gives each request a trace identifier and records spans for the gateway, service, cache, database, and downstream calls. Use it to compare a successful request with a timeout and locate the slow hop. Track pool activity, queue depth, rejections, cache misses, retries, and database behavior alongside latency. These signals help separate “the code got slower” from “we are waiting longer.”

~~~mermaid
flowchart TD
    Alert[Latency SLO or client timeout] --> Trace[Find affected request traces]
    Trace --> Compare[Compare fast and slow paths]
    Compare --> Signals[Check pools, queues, retries, cache, DB, payload]
    Signals --> Cause[Identify likely bottleneck]
    Cause --> Change[Reduce work or isolate dependency]
    Change --> Canary[Mirror or canary production traffic]
    Canary --> Verify[Check percentiles and correctness]
    Verify -->|Improved| Guard[Keep dashboard and alert]
    Verify -->|Regressed| Change
~~~

*Figure 7. Diagnose a real request, make a bounded change, and verify it under production-like traffic.*

An **SLI** (service-level indicator) is a measurement, such as success rate or the fraction of requests under a latency threshold. An **SLO** (service-level objective) is the goal for that measurement over a period. If the system is spending its error budget too quickly, the team should prioritize restoring the objective rather than continuing to add risk.

The speaker warns against using staging latency as a production benchmark and recommends controlled production validation, such as traffic mirroring where allowed. Avoid synchronous logging on the hot path and instrument pools before their queues silently grow.

**Limit:** An SLO is only useful if it measures what users care about. A global p95 can hide a badly affected client, region, or operation. Slice the data enough to reveal those cases without producing unmanageable cardinality.

## Putting the pieces together

Here is the practical loop:

1. Choose the end-to-end latency objective and the percentile/client scope.
2. Draw the full request and return path; budget each hop and reserve room for variation.
3. Mark dependencies as required or optional. Parallelize independent required work.
4. Set deadlines, retry rules, pool sizes, queue limits, and overload outcomes.
5. Choose cache freshness and fallback behavior based on each client’s correctness needs.
6. Trace production requests and watch percentiles plus pool, queue, retry, cache, and database signals.
7. Validate changes with controlled traffic, then keep the guardrails in place.

The key trade-off is not “fast versus correct” in the abstract. It is deciding exactly where a client can accept approximation or delay, then protecting the operations where it cannot.

## Open decisions for your system

- Is “under 100 ms” a p95 or p99 objective? Does it apply to every region and client?
- Which downstream results are required before returning, and which can arrive later?
- What is the remaining deadline before each call starts? Which operations are safe to retry?
- How will the service behave when its worker pool or queue is full?
- Which fields can be cached, how stale may they be, and how are updates invalidated?
- Which partition key distributes the real traffic without violating regional constraints?
- Which dimensions (client, route, region, cache status) are needed to uncover localized pain?

## Knowledge check

1. **Budget:** If the gateway takes 9 ms against a 5 ms allowance, name two possible responses besides hoping later hops are faster.
2. **Fan-out:** Three independent required calls take 18, 27, and 42 ms. What dominates the parallel portion, and what dominates if they run serially?
3. **Capacity:** Why can increasing a thread pool make p99 worse? What should you observe before increasing it?
4. **Resilience:** Why should a retry be bounded and usually require an idempotent operation? Give an example of a safe fallback and an unsafe one.
5. **Caching:** Why might a product recommendation tolerate stale data while checkout price cannot?
6. **Measurement:** How can p95 look healthy while a client reports timeouts? Which trace and metric dimensions would you inspect?

### Kotlin implementation exercise

Implement a small request planner that enforces a total latency deadline and separates required data from optional enrichment.

- **Inputs:** a total budget in milliseconds; a list of calls, each with a name, estimated duration, and required/optional flag; and a per-call timeout cap.
- **Expected output:** a plan showing which required calls can run in parallel, the timeout assigned to each, and what fallback or omission is used for optional calls that do not finish within the budget.
- **Acceptance criteria:**
  - The plan never assigns a timeout greater than the remaining total budget.
  - Required calls are not silently dropped.
  - Optional calls have an explicit fallback or omission result.
  - A call with no remaining budget produces a bounded failure result instead of an unbounded wait.
  - The implementation includes tests for all calls fitting, one required call exceeding budget, and optional enrichment timing out.

Do not optimize the arithmetic first. Make the deadline, required/optional distinction, and fallback policy visible in the types and output.

## Source note

The supplied PDF URL’s filename is **QConLND26-SaranyaVedagiri-EngineeringSpeedatScale.pdf**, which resembles the title of Vedagiri’s related [InfoQ article, “Engineering Speed at Scale — Architectural Lessons from Sub-100-ms APIs”](https://www.infoq.com/articles/engineering-speed-scale/). I could not inspect the signed PDF itself because it stalled in the browser. This lesson is based on the talk’s transcript; slide-specific material has not been verified.
