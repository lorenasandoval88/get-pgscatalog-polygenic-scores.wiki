
Retrieve one or more **Polygenic Scores (PGS)** from the PGS Catalog while **prioritizing the local cache**.

This function first attempts to load requested scores from the cached dataset `pgs:all-score-summary`. 
If the requested IDs are not present in the cache, it fetches the missing scores from the **PGS Catalog REST API**.

The function also computes summary statistics for the retrieved scores.

---

## Example 

### Fetch one or more scores by id

```
const sdk = await import("https://lorenasandoval88.github.io/get-pgscatalog-scores/dist/sdk.mjs");
const result = await sdk.loadScores([
  "PGS000001",
  "PGS000002",
  "PGS000003"
]);

console.log("Scores:", result.scores);
```

```
{
  scores: [
    { id: "PGS000001", trait_reported: "Breast cancer" },
    { id: "PGS000002", trait_reported: "Coronary artery disease" }
  ],
  summary: {
    totalScores: 2,
    uniqueTraits: 2,
    variants: {
      min: 28,
      max: 313,
      mean: 170.5,
      median: 170
    }
  }
}
```


---
## Workflow

When `loadScores()` runs, it performs the following steps:

1. **Normalize input IDs**
   - Accepts a single ID or an array of IDs
   - Converts input to a cleaned array
   - Removes empty values
   - Removes duplicates

2. **Check cached dataset**
   - Reads cached dataset `pgs:all-score-summary`
   - Ensures cache is **less than 3 months old**

3. **Extract scores from cache**
   - Builds a lookup map of cached scores by ID
   - Retrieves requested scores from cache if available

4. **Fetch missing scores**
   - If some IDs are missing from the cache
   - Fetch only the missing IDs from the API using `fetchScores()`

5. **Combine results**
   - Merge cached scores and newly fetched scores
   - Maintain the original request order

6. **Compute summary**
   - Generate summary statistics using `computeSummary()`

7. **Return results (JSON)**


## Key Features

- Uses **local cache first** for faster loading  
- Fetches **only missing scores** from the PGS Catalog API  
- Supports **single ID or multiple IDs** as input  
- Automatically **cleans and deduplicates input IDs**  
- Computes **summary statistics for the retrieved score subset**  
- Handles **API errors gracefully** and returns available results
---
## Related Functions

| Function | Purpose |
|--------|--------|
| `fetchScores()` | Fetch one or more polygenic scores from the PGS Catalog REST API |
| `computeSummary()` | Generate summary statistics for a collection of PGS scores |
| `getStoredScoreSummary()` | Retrieve cached score data from LocalForage storage |
| `isCacheWithinMonths()` | Check whether cached data is still valid based on its age |