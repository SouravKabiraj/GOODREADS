# How Agoda put shareable filters in the address bar

Imagine filtering a deals table, copying its link, and watching a teammate open the unfiltered page. The filter lived in your tab, so the link carried only the page address. Agoda’s internal customer relationship management system puts the applied filter in a URL query parameter, a named value after the `?`. It writes the filter in **RSQL**, a compact language for expressing conditions and how they combine. When a teammate opens the link, the application reconstructs the filter controls and queries the current records available to that teammate. [Original article by Surapus Mooljaras, Agoda Engineering, November 26, 2026][agoda]

## Before you start

You’ll need basic familiarity with URLs, `AND` and `OR` in a SQL `WHERE` clause, and Kotlin on the JVM for the exercise. The lesson uses readable field names and sample data. Agoda’s production filter selectors use numeric column IDs. [Agoda’s article, Figure 1 caption][agoda]

After working through the lesson, you should be able to

1. Choose where to store a filter based on how people reopen or share it.
2. Read comparisons, membership lists, and logical groups in RSQL and explain why Agoda chose it.
3. Trace a filter from the dialog to the URL, back into the controls, and into a database query.
4. Explain how field validation, bound values, and recipient permissions work together.
5. Decide when to use flat parameters, an RSQL expression, or a saved-view ID.

## 1. Give the applied filter a home

Start with `/deals?status=active`. A browser can send that same parameter on refresh, and a teammate receives it when they open the copied link. Think of passing along a recipe card. The card tells the next person what to make using the ingredients they have today. In the same way, the link carries the selection criteria, while opening it queries the data available at that moment.

```mermaid
flowchart LR
    F["Apply the active-status filter"] --> U["/deals?status=active"]
    U --> R["Refresh this tab"]
    U --> T["Teammate opens copied link"]
    R --> A["Read status and load current matches"]
    T --> A
```

*Figure 1. Once the applied filter travels with the address, both entry points can reconstruct it.*

| Where state lives | What it buys you | Cost for shareable views |
| --- | --- | --- |
| Page component memory | Simple state while the page is open | A full reload drops it, and a copied URL omits it. |
| Browser storage | `sessionStorage` survives reloads in the same tab. `localStorage` persists across browser sessions for the same site and can be shared by its tabs. | A teammate’s browser has its own storage. Tabs using the same `localStorage` key can overwrite one another. |
| Database | Named views, defaults, and a stable link containing a view ID | The application must store, retrieve, and manage the view. |
| URL query parameter | A self-contained link for refresh, bookmarks, and sharing | The encoded state must fit through the systems that carry the link. |

Agoda wanted people to share temporary filters without creating saved-view records. The URL became the **source of truth**, the value the page uses to recover an applied filter on load. A dialog can hold edits in memory until the user clicks Apply. [Agoda’s article, “Options for storing filter state” and “Why we chose the URL”][agoda] · [MDN on browser storage][storage]

## 2. Write a rule that keeps its groups

Suppose a deal qualifies by meeting both requirements on one checklist, or by meeting a separate membership requirement. The rule is **(active AND in APAC) OR (gold or silver tier)**. Each checklist maps to a group that the deal can satisfy on its own. A closed gold deal qualifies through membership. An active bronze deal in Europe satisfies neither group. A flat list of field/value pairs would need extra rules to convey these relationships.

```text
(status==active;region==APAC),tier=in=(gold,silver)
```

In `status==active`, `status` is the **selector** (the field), `==` is the comparison operator, and `active` is the argument. RSQL uses `;` for AND and `,` between expressions for OR. Inside the `=in=` argument list, commas separate values. The parser uses **precedence** to decide which operation groups first. AND binds more tightly than OR, and parentheses can override that order. The parentheses around the AND group in this example make the intended grouping visible. [RSQL parser grammar][rsql]

```mermaid
flowchart LR
    D["One deal"] --> A{"Active and in APAC?"}
    A -->|Yes| M["Include deal"]
    A -->|No| B{"Tier is gold or silver?"}
    B -->|Yes| M
    B -->|No| S["Skip deal"]
```

*Figure 2. Either branch can qualify a deal. The decision path illustrates the logic independently of database evaluation order.*

Think of RSQL as shorthand with a shared legend. A team could invent its own marks, but it would also have to teach every reader which marks are punctuation and which are part of a value. Agoda compared these options in “Options we considered” and “Why we chose RSQL.” [Agoda’s article][agoda]

| Format | Trade-off for this use case |
| --- | --- |
| Custom syntax | Compact and tailored to the dialog. The team would own grammar, escaping, parsing, tests, and documentation. |
| JSON | Explicit structure and standard parsers. Repeated keys and punctuation make encoded links longer. |
| OData | Broad API query capabilities and readable operators such as `eq` and `and`. Its expression was longer in Agoda’s comparison. |
| Elasticsearch Query DSL | A JSON-based query language suited to Elasticsearch. Its structure added verbosity in the URL. |
| RSQL | The shortest of the three established query languages in Agoda’s comparison, with a documented grammar and an existing Java parser. Symbolic operators take some learning. |

There are two layers of escaping. For RSQL, quote a literal containing a comma, as in `market=='Korea, South'`. For the URL, encode the entire RSQL string as a single query parameter value. A URL library can recover that value before parsing RSQL. Splitting the expression on commas would also split quoted values and membership lists. Passing an already encoded value to a URL builder that encodes it again can leave `%` escapes in the string received by the RSQL parser. [RSQL argument grammar][rsql] · [MDN on query parameter encoding][url-params]

## 3. Read the expression as a tree

An **abstract syntax tree** (AST) is a structured representation of parsed text. Picture a folder containing two ways to qualify for a deal. One subfolder holds two required checks, and the other route is a single tier check. The tree makes this structure explicit. Its branches specify how child checks combine, and its leaves hold comparisons.

```mermaid
flowchart TD
    O["OrNode"] --> A["AndNode"]
    O --> T["ComparisonNode · tier in gold or silver"]
    A --> S["ComparisonNode · status equals active"]
    A --> R["ComparisonNode · region equals APAC"]
```

*Figure 3. The root combines two routes to a match. The two tier values belong to one comparison node.*

The parser gives the application string arguments. **Field metadata**, the application’s definition of a field and its allowed operations, determines how to interpret them. For instance, an operator comparing `guestCount` to `10` needs the number ten, while a comparison against a room code might keep `10` as text. RSQL can express nested trees beyond Agoda’s dialog model of OR between groups of AND conditions. A page that receives a valid expression such as `status==active;(region==APAC,tier==gold)` needs a policy for shapes its controls cannot restore directly. The article leaves that behavior open. [Agoda’s article, “Representing filters as a tree”][agoda] · [RSQL parser grammar][rsql]

## 4. Follow the filter through Apply and reopen

Think of a customer who keeps a copy of an order slip. The customer can use it to reconstruct what they selected, and the kitchen can use its contents to decide what to prepare. The RSQL expression serves both readers. Each reader interprets it for its own job. Agoda built the interface with **Vaadin Flow**, a Java web UI framework. The same design can be used wherever an application can read and update query parameters. [Agoda’s article, “How a filter moves through the application” and “When this approach fits”][agoda] · [Vaadin’s routing guide][vaadin]

```mermaid
sequenceDiagram
    actor U as User
    participant D as Filter dialog and table
    participant L as Page URL
    participant B as Backend
    participant DB as Read-only database
    alt Apply a filter
        U->>D: Apply selected conditions
        D->>D: Build tree and serialize to RSQL
        D->>L: Store encoded filter parameter
    else Open a saved link
        U->>L: Reopen the saved link
        L-->>D: Supply filter parameter on page load
        D->>D: Decode and parse to restore controls
    end
    D->>B: Request rows using the RSQL expression
    B->>B: Parse RSQL and validate fields and values
    B->>DB: Query permitted records using bound values
    DB-->>B: Matching rows
    B-->>D: Show matching rows
```

*Figure 4. The URL carries the serialized expression. The interface and backend create their own trees when they parse it.*

1. **Apply.** The dialog builds a tree from its controls. Serializing it turns that structure into RSQL text. The application updates the URL and refreshes the table.
2. **Reopen.** The page reads the saved parameter and parses it into a tree. It uses the tree to restore the controls, then requests rows matching the expression.
3. **Query.** The backend parses the same expression independently. It translates logical nodes to grouped `AND` and `OR` predicates, which are tests in a `WHERE` clause. Comparisons become approved database operations with values supplied as parameters. Agoda uses `ILIKE` for case-insensitive text comparison in its example and passes the tier values as a bound list. [Agoda’s article, “Retrieving matching records”][agoda]

This Kotlin/JVM snippet isolates the URL transport step. It constructs an example URL with exactly one query parameter, then confirms that reading it back recovers the original RSQL string. In a page with multiple parameters, use the routing framework’s query-parameter accessor to retrieve the filter.

```kotlin
import java.net.URI
import java.net.URLDecoder
import java.net.URLEncoder

fun main() {
    val rsql = "(status==active;region==APAC),tier=in=(gold,silver)"
    val encoded = URLEncoder.encode(rsql, Charsets.UTF_8)
    val address = URI.create("/deals?advancedFilter=$encoded")

    val encodedFilter = address.rawQuery.removePrefix("advancedFilter=")
    val recovered = URLDecoder.decode(encodedFilter, Charsets.UTF_8)
    check(recovered == rsql)
}
```

## 5. Apply a filter inside the recipient’s access boundary

A saved filter is like a call slip at a records office. It describes what the visitor wants to see. Staff still check which archive and files that visitor may access, then use the office’s own catalog to look them up. In Agoda’s system a **tenant** is an account boundary used to scope access. A recipient signs in with their own account, and the system applies the filter within their permitted rows and columns. Searchable fields are restricted too. The article says personally identifiable information is kept outside the CRM database and assignee filters use internal IDs, while names from another service are used for display. [Agoda’s article, “Security and access boundaries”][agoda]

```mermaid
flowchart TD
    F["RSQL from the editable link"] --> V["Parse and validate selector, operator, and typed arguments"]
    R["Signed-in recipient"] --> P["Resolve permitted rows and searchable or visible fields"]
    V --> Q["Build the grouped predicate with approved SQL fragments"]
    P --> Q
    Q --> B["Bind values and execute on a read-only database"]
    B --> M["Return permitted rows that match"]
```

*Figure 5. Input validation, query construction, and access checks each enforce a different part of the request.*

An **allowlist** maps permitted selectors and operators to application-controlled SQL fragments. SQL parameters stand for values. Column names and operators come from the allowlist. Here is a teaching example using JDBC-style `?` placeholders. The values bind in order as `active`, `APAC`, `gold`, and `silver`. The two tier placeholders illustrate the same membership test as Agoda’s bound list. [Agoda’s article, “Retrieving matching records” and “Constructing SQL safely”][agoda]

```sql
WHERE ((deal_status ILIKE ? AND sales_region ILIKE ?) OR partner_tier IN (?, ?))
```

SQL pattern matching adds another layer. `%` and `_` are wildcards in `LIKE` and `ILIKE`, so literal containment searches escape them before adding their own wildcard pattern. A read-only database restricts writes. Row and column authorization still governs reads. [Agoda’s article, “Security and access boundaries”][agoda] · [PostgreSQL pattern matching][postgres]

The logical scope of the query is `permitted_rows AND (group_one OR group_two)`. Keep the whole user expression grouped when adding permissions. If a second OR branch ends up outside the permission predicate, that branch can match independently. This is a teaching example of preserving the tree boundaries during translation.

## 6. Decide how much the URL should carry

Think of a claim ticket. A few separate details can fit in labeled boxes. A small set of qualifications can travel as a written rule. A larger request can use a claim number that points to a stored form. The web equivalents are flat query parameters, an RSQL parameter, and a saved-view ID.

```mermaid
flowchart TD
    S{"Named view or expression too large for the tested URL path?"}
    S -->|Yes| I["Store the view and put its ID in the URL"]
    S -->|No| G{"Does the filter need grouped conditions?"}
    G -->|No| P["Use ordinary query parameters"]
    G -->|Yes| R["Use an RSQL query parameter"]
```

*Figure 6. The shape of the filter and the way users reopen it guide the storage choice.*

- **Keep independent settings flat.** Agoda proposes adding settings such as sort order, page number, search text, and visible columns as separate parameters next to `advancedFilter`. Sorting can affect query construction while staying outside the filter tree. [Agoda’s article, “Extending the approach beyond advanced filters”][agoda]
- **Reuse the pipeline with page-specific fields.** Agoda moved from the deals page to properties, hotel chains, and operational tickets. Each page supplies the fields it supports and the mappings for translating its conditions. Treat field identifiers and operator meanings as a contract for existing links. For example, retiring a selector creates a decision about how old bookmarks should open. [Agoda’s article, “Reusing the filter across pages”][agoda]
- **Treat URL length and query cost separately.** Measure the encoded link through the browser, proxies, servers, and tools where people share it. A saved-view ID can shorten the link while leaving the underlying query just as expensive. The application still checks who can open the saved view and which matching rows they may see. The article discusses server-side saved views and possible limits on nesting, condition count, and membership list size as future decisions. [Agoda’s article, “Trade-offs”][agoda]

## Knowledge check

1. A filter survives refresh in one browser but disappears from a copied link. Which storage choice would solve the sharing problem, and when would you instead use a saved-view ID?
2. Where does each comma in `(status==active;region==APAC),tier=in=(gold,silver)` belong? How does quoting change the meaning of the comma in `market=='Korea, South'`?
3. Which node is the root of the example AST? What representation crosses the URL boundary, and what does each reader build from it?
4. A teammate can open your link but has access to fewer records. Where should the system enforce their scope, and how should it combine that scope with the filter’s OR branches?
5. Which parameters would you use for sorting and page number? If you move a long expression behind a saved-view ID, what query-cost problem can remain?

### Kotlin exercise · Restore a shared deals filter

Implement a small Kotlin/JVM program that takes an encoded deals URL and a list of sample deals. Read `advancedFilter`, parse its decoded value with the Java `rsql-parser` library, and restore the groups as a Kotlin value such as `List<List<Condition>>`. Each inner list holds conditions joined by AND. The outer list holds alternatives joined by OR. Evaluate those groups against the sample rows in memory and return the matching IDs in input order. Use `status`, `region`, and `tier` as the allowed selectors and support `==` with one argument and `=in=` with one or more arguments. Use case-sensitive comparisons for the exercise so the outcome is independent of database collation, the rules a database uses to compare text. [Java RSQL parser usage][rsql-usage]

Use the encoded URL `/deals?advancedFilter=%28status%3D%3Dactive%3Bregion%3D%3DAPAC%29%2Ctier%3Din%3D%28gold%2Csilver%29` with these records.

| ID | Status | Region | Tier |
| ---: | --- | --- | --- |
| 101 | active | APAC | bronze |
| 102 | closed | EMEA | gold |
| 103 | active | EMEA | bronze |
| 104 | closed | APAC | bronze |
| 105 | closed | EMEA | silver |

Your program passes when it produces these observable results.

- The restored model has two groups of sizes `2` and `1`. The second group contains one condition with two arguments, `gold` and `silver`.
- The match result is `[101, 102, 105]`. Records `103` and `104` each satisfy only half of the first group and fail the second group.
- Opening `/deals?advancedFilter=region%3D%3D%27Korea%2C+South%27` restores a single region comparison with the argument `Korea, South`. A sample deal with exactly that region matches.
- A present filter with malformed syntax, an unknown selector such as `unknown==active`, or a shape such as `status==active;(region==APAC,tier==gold)` returns a clear error before evaluating rows. The last expression is valid RSQL and outside this exercise’s supported group shape.

[agoda]: https://medium.com/agoda-engineering/how-rsql-in-the-address-bar-simplified-our-filter-state-management-2f0d4a5980e8
[rsql]: https://github.com/jirutka/rsql-parser#grammar-and-semantic
[rsql-usage]: https://github.com/jirutka/rsql-parser#how-to-use
[storage]: https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API
[url-params]: https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams#percent_encoding
[vaadin]: https://vaadin.com/docs/latest/flow/routing/additional-guides/query-parameters
[postgres]: https://www.postgresql.org/docs/current/functions-matching.html#FUNCTIONS-LIKE
