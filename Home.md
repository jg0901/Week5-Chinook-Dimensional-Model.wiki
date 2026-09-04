# Overview

Converts the normalised Chinook dataset into a star schema through a
Raw → Clean → Mart pipeline in Databricks, and answers six business questions
from it.

## Purpose

Chinook is an OLTP database: 11 tables in third normal form, built for writes.
Answering a question like *"which genres generate the most revenue in each
country?"* means chaining five or six joins written from scratch every time.

This project restructures it for reads. A single fact table at invoice-line grain
with four conformed dimensions turns each business question into a two- or
three-table join that reads like the question itself.

## Architecture

```
11 CSVs ──► Week5.raw ──► pre-cleaning analysis ──► Week5.clean ──► Week5.mart ──► 6 views ──► dashboard
                 ▲               │
                 └───────────────┘
           findings fed back into ingestion
```

| Layer | Purpose | Objects |
|---|---|---|
| `Week5.raw` | source fidelity — CSVs as loaded, explicit schemas, no transformation | 11 tables |
| `Week5.clean` | typed, trimmed, null-standardised, DQ-tagged | 11 tables |
| `Week5.mart` | star schema for analysis | 4 dims + 1 fact + 1 aggregate |
| views | one per business question | 6 views |

Pre-cleaning analysis is not a layer — it is a read-only profiling stage between
raw and clean. It is where the parsing bug was found, and its findings sent us
back to change the ingestion step.

Every table is built with `CREATE OR REPLACE`, so the notebook is safe to re-run:
running it twice gives the same result as running it once.