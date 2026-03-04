# get-pgscatalog-polygenic-scores SDK

JavaScript SDK for retrieving and summarizing **Polygenic Scores (PGS)** from the [**PGS Catalog REST API**](https://www.pgscatalog.org/rest), with **browser caching using LocalForage**.

The SDK enables browser-based exploration of PGS metadata and trait associations without requiring server-side infrastructure.

---

# Workflow Overview

The SDK follows this workflow when loading polygenic score data:

### Step 1 — Check Local Browser Cache
The SDK first checks **LocalForage storage** for previously cached PGS data.

### Step 2 — Validate Cache Age
If cached data exists and is **less than 3 months old**, it is used immediately.

### Step 3 — Fetch From PGS Catalog API
If cache is missing or outdated, the SDK retrieves score metadata from:
the [**PGS Catalog REST API**](https://www.pgscatalog.org/rest)

### Step 4 — Compute Summary Statistics
The SDK computes summary statistics including:

- total number of PGS scores
- number of unique traits
- variant count statistics
- score counts per trait
- release year distribution

### Step 5 — Cache Results
The retrieved scores and computed summaries are stored locally using **LocalForage**.

### Step 6 — Render Statistics and Visualizations
If used in a UI environment, the SDK can render:

- score summary statistics
- trait distribution charts (Plotly)
- trait-linked score summaries

---

# Data Source

PGS Catalog REST API

https://www.pgscatalog.org/rest/

---

# Core API Functions

---

# Score Retrieval Functions

## `fetchOneScore(id)`

Fetch metadata for a **single PGS score**.

### Parameters
