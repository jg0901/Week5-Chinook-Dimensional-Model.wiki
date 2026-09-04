
## Objective

Convert the normalized Chinook dataset into a dimensional model built for reads, deployed as a Raw → Clean → Mart
pipeline in Databricks, and use it to answer six business questions.

## Purpose

Chinook is an OLTP database: 11 tables in third normal form, built for writes.
Answering a question like *"which genres generate the most revenue in each
country?"* means chaining five or six joins written from scratch every time.

This project restructures it for reads. A single fact table at invoice-line grain
with four conformed dimensions turns each business question into a two- or
three-table join that reads like the question itself.

Two things came out of the work beyond the six answers:

- a **CSV parsing bug** that had silently corrupted six track records
- proof that the dataset is **synthetic**, which explains why several answers are
  flat — and why reporting that honestly is the correct result
