Welcome to the get-pgscatalog-polygenic-scores wiki!


# get-pgscatalog-polygenic-scores SDK

JavaScript SDK for retrieving and summarizing **Polygenic Scores (PGS)** from the **PGS Catalog REST API**, with **browser caching using LocalForage**.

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
