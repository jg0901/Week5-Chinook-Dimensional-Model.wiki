# Chinook Dimensional Model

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