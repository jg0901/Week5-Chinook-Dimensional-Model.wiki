# Chinook Dimensional Model — Documentation

---

## Objective

Convert the normalized Chinook dataset into a dimensional model built for reads, deployed as a Raw → Clean → Mart
pipeline in Databricks, and use it to answer six business questions.


<!-- ─────────── new %md cell ─────────── -->

## 1. Data flow


```

  11 CSV files (Unity Catalog Volume)
        │
        ▼
  ┌───────────────┐
  │  Week5.raw    │  landed as-is, explicit schema, no transformation
  └───────┬───────┘
          ▼
  ┌────────────────────────┐
  │  Pre-cleaning analysis │  key uniqueness · completeness ·
  └───────┬────────────────┘  distributions · referential integrity
          │
          └──► fed back into ingestion (Track.csv reloaded with escape => '"')
          ▼
  ┌───────────────┐
  │  Week5.clean  │  cast · trim · null-standardize · DQ flags · Validations
  └───────┬───────┘  11 tables, 1:1 with raw
          ▼
  ┌───────────────┐
  │  Week5.mart   │  star schema — 4 dims, 1 fact, 1 aggregate
  └───────┬───────┘
          ▼
     6 views  →  Dashboard

```

| Layer | Purpose | Objects |
|---|---|---|
| `Week5.raw` | source fidelity — CSVs as loaded | 11 tables |
| `Week5.clean` | typed, standardized, DQ-tagged | 11 tables |
| `Week5.mart` | star schema for analysis | 4 dims + 1 fact + 1 aggregate |
| views | one per business question | 6 views |

<!-- ─────────── new %md cell ─────────── -->
## 2. How to Run

### Prerequisites

- A Databricks workspace with Unity Catalog enabled
- A running SQL warehouse or cluster
- The 11 Chinook CSVs in a Unity Catalog volume
- Permission to create schemas in the `Week5` catalog.
- One notebook (`week5_chinook`) that contains all queries.


**Run All**, top to bottom. The notebook creates its own schemas
(`Week5.raw`, `Week5.clean`, `Week5.mart`) and runs in a few minutes on a small
warehouse.

Every table is built with `CREATE OR REPLACE`, so the notebook is safe to re-run —
running it twice gives the same result as running it once, and Run All works from
an empty catalog.

### Run order

| Section | Builds | Depends on |
|---|---|---|
| 0. Setup | 3 schemas | — |
| 1. Raw | 11 tables | the CSV volume |
| 2. Pre-cleaning analysis | nothing (read-only checks) | Raw |
| 3. Clean | 11 tables | Raw |
| 4. Mart | 4 dimensions, 1 fact, 1 aggregate | Clean |
| 5. Views | 6 business-question views | Mart |
| 6. Findings | nothing (markdown) | — |



<!-- ─────────── new %md cell ─────────── -->
## 3. Modelling journey

### Grain

**One row per invoice line.** This is the finest level the source supports,
and every measure on the fact must be true at that grain.

### Star schema

```

                 dim_time
                     │
  dim_customer ── fact_invoiceline ── dim_track
                     │
                dim_employee

```

| Object | Grain | Key columns |
|---|---|---|
| `fact_invoiceline` | invoice line | `invoice_line_id` (PK), `invoice_id`, 4 FKs, 3 measures |
| `dim_customer` | customer | `customer_id` |
| `dim_employee` | employee | `employee_id` |
| `dim_track` | track | `track_id` |
| `dim_time` | date | `invoice_date` |
| `customer_spend_tier` | customer | derived aggregate, built after the fact |

### Design decisions

**One wide track dimension instead of five small ones.** Track, album, artist,
genre and media type are combined into a single `dim_track`. Queries about
genre or artist join one table instead of chaining through several.

**Foreign keys copied onto the fact.** `customer_id`, `employee_id` and
`invoice_date` live on the fact row even though they come from the invoice
header and customer record. Every dimension is one join away.

**`invoice_id` has no dimension table.** Everything the invoice described was
moved elsewhere — the date to `dim_time`, the customer to `dim_customer`,
billing address dropped, total recalculated from the lines. Only the ID is
left, so it stays on the fact as a *degenerate dimension*. We keep it because
order-level metrics like average order value need a way to group lines into
orders.

**Personal Identifiable Information stop at the clean layer.** Email, phone, fax, address, and
postal code exist in `Week5.clean` but never reach the mart. More people can
read mart tables, and none of the six questions need them.

**Spend tier is not part of `dim_customer`.** It is calculated from the fact
table, so putting it in the dimension would mean building the fact first. It
lives in its own `customer_spend_tier` table, built after the fact.




<!-- ─────────── new %md cell ─────────── -->
## 4. Data quality framework

### Principle: gate on business need, measure everything else

Two different mechanisms:

|  | Rules (gates) | Profiling (measurement) |
|---|---|---|
| Coverage | business-critical columns only | every column |
| Output | per-row verdict (`dq_status`) | per-column aggregate |
| Purpose | block unusable rows | understand the data |

### The three statuses

| Status | Meaning | Effect |
|---|---|---|
| `REJECT` | row is unusable — identity or join is broken | filtered out at the mart |
| `WARN` | row is real but degrades a specific question | kept; bucketed as `'Unknown'` |
| `PASS` | no issue | kept |

### Facts are stricter than dimensions

A customer with no country is still a customer. We flag them `WARN`, keep them,
and set their country to `'Unknown'` in `dim_customer` — so their revenue still
shows up in the genre-per-country report instead of disappearing from the totals.

A fact row is different. If its key is broken it won't match any dimension, so
it drops out of every total without raising an error — the numbers just come out
too low. Because of that, `fact_invoiceline` has **no `WARN` tier**: every
problem is a `REJECT`.

### Flag, never delete

The clean layer keeps every row and labels it. Rows are only excluded later, at
the mart (`WHERE dq_status != 'REJECT'`). If we deleted bad rows in clean we
could never report on what was wrong with them.

### Deliberate non-decisions

Things we considered and chose **not** to do, with reasons:

| Not done | Why |
|---|---|
| Cast PostalCode to INT | destroys leading zeros; Chinook has alphanumeric codes |
| Deduplication step | source is normalized and loaded with `CREATE OR REPLACE`; we asserted key uniqueness instead |
| Drop columns at clean | the mart selects down; dropping early means rebuilding for a future question |
| Remove price "outliers" | they were a parser bug, not outliers |

Change the data only when you've seen a reason to. Keep the checks either way.



<!-- ─────────── new %md cell ─────────── -->
## 5. Challenge 1 — the CSV parsing bug

### What we saw

The track price distribution returned four values that were not prices:

| UnitPrice | tracks |
|---|---|
| 5,760,129.00 | 1 |
| 4,195,542.00 | 1 |
| 274,504.00 | 1 |
| 142,081.00 | 1 |
| 1.99 | 213 |
| 0.99 | 3,284 |
| NULL | 2 |

### What we almost did

Treat them as statistical outliers and exclude them. That would have deleted
good data and left the underlying defect in place for the next load.

### Diagnosis

The magnitudes matched other columns — 5.7M and 4.2M are `Bytes`-scale;
274K and 142K are `Milliseconds`-scale. Inspecting the rows confirmed a
**field shift**:

```
Track 3412 as parsed:
  Name         "\"\"Eine Kleine Nachtmusik\"\" Serenade In G"
  AlbumId      NULL      ← should be 281
  MediaTypeId  281       ← actually AlbumId
  GenreId      2         ← actually MediaTypeId
  Composer     "24"      ← actually GenreId
  Bytes        348971    ← actually Milliseconds
  UnitPrice    5760129   ← actually Bytes
```

**Root cause:** the track name contains doubled quotes (`""`), the RFC 4180
way to escape a quote inside a quoted field. Spark's default CSV `escape`
character is a **backslash**, not a doubled quote. The parser split the field
and everything after it shifted one or two positions.

**Six rows** were affected, not four — four with wrong prices, two with NULLs.
`3,284 + 213 + 6 = 3,503`, the full track count.

### Fix

```sql
read_files(..., quote => '"', escape => '"', multiLine => true, ...)
```

### What we learned

Profile distributions before cleaning. The query ran without error and the data looked plausible at a glance — only looking at the shape of the values
exposed it. 


<!-- ─────────── new %md cell ─────────── -->

## 5. Challenge 2 — the dataset is synthetic

Several answers came back flat. We checked whether that was our analysis or the data, and found the same signature at four independent grains.

### The 38-track signature

| Grain | Finding |
|---|---|
| per customer | 58 of 59 bought **exactly 38 tracks** (one bought 36) |
| per month | 20 of 24 months sold **exactly 38 tracks** across exactly 7 orders |
| per country | `units = 38 × customers` — every country, no exceptions |
| spend | `38 × $0.99 = $37.62` — the exact spend of **30 of 59 customers** |

### The pricing identity

With only two price points, spend is fully determined by counts:

```
spend = 0.99 × (tracks bought) + 1.00 × (premium tracks bought)
```

The coefficient on premium tracks is **1.00**, not 1.99 — it is the
*difference* between the two prices. Price every track at $0.99, then add one
dollar for each that was actually $1.99.

We reconstructed every customer's spend from track counts alone and it matched
to the cent for all 59. This also explains why only 12 distinct spend values
exist, all exactly $1.00 apart.

### Consequence

Purchase volume is **fixed by construction**. The only variation anywhere in
the dataset is product mix — how many $1.99 video tracks happened to land in a
basket, a month, or a country.

This does not invalidate the pipeline. The star schema, DQ layer,
referential integrity checks and reconciliation all stand. It changes how we
*phrase* the business answers: we report "flat, and here is why" rather than
reading noise from a seven-order month as a trend.

<!-- ─────────── new %md cell ─────────── -->

## 6. Validations

Checks built into the pipeline, and what each proves.

| Check | Layer | Proves |
|---|---|---|
| Row counts per table | raw | every file landed |
| `rows = non_null_keys = distinct_keys` | raw | primary keys unique — replaces a dedup step |
| Completeness profile (every column) | raw / clean | which columns are populated, informs the DQ rules |
| Value distributions | raw | **caught the CSV parsing bug** |
| Referential integrity, 9 FKs | raw / clean | no orphan keys |
| `dq_status` breakdown | clean | how many rows are degraded and why |
| `SUM(line_amount)` vs `invoice_total` | clean | the fact reconciles to the invoice header |
| Clean revenue = mart revenue | mart | no rows lost to a join in the fact build |
| Fact FK orphans | mart | every fact row joins to all four dimensions |
| Dim `rows` vs `distinct keys` | mart | no dimension will fan out the fact |
| Revenue survives the full star join | mart | the star works end to end |

### Notes on two of them

**Orphans are not nulls.** A `track_id` of 9999 pointing at a track that does
not exist is populated, non-null, and still breaks the join. Null checks
cannot find it — only attempting the join can.

**Dimension key uniqueness is the one that would hurt most.** A duplicate key
in a dimension fans out the fact and multiplies revenue, silently. This is the
failure a dedup step would have prevented, so the assertion has to be read,
not just run.


<!-- ─────────── new %md cell ─────────── -->

## 7. Team process
- Conventions agreed before any SQL was written. Schema names (raw/clean/mart), table names, and column names were fixed up front so that work done in parallel would compose without rework. This is the most common failure mode in a shared notebook — two people naming the same concept differently — and agreeing it first cost minutes rather than a merge.
- Pre-cleaning analysis was split by table, two to three tables per member. Each member profiled their own tables: key uniqueness, completeness, value distributions, referential integrity.
- Whoever profiled a table should also try to clean it. The person who found an issue proposed the cleaning step, so context never had to be handed off.
- Findings were consolidated into a shared document before cleaning was finalized. All issues found were shared during checkpoint meeting. 
- One person finalized the queries for cleaning and validations and for mart layer.
- Dimensions were distributed only after the clean layer was done.


<!-- ─────────── new %md cell ─────────── -->

