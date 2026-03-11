## loadAllScores()

Retrieve **all Polygenic Scores (PGS)** from the PGS Catalog while **prioritizing the local cache**.

This function first attempts to load the complete PGS dataset from the cached dataset  
`pgs:all-score-summary`.

If the cache is missing or older than **3 months**, the function fetches all scores from the **PGS Catalog REST API**, computes summary statistics, and stores the results locally using **LocalForage**.

The function returns both:

- the full list of PGS scores
- a computed summary of the dataset

---

## Example

### Load all PGS scores

```javascript
const sdk = await import("https://lorenasandoval88.github.io/get-pgscatalog-scores/dist/sdk.mjs");

const result = await sdk.loadAllScores();

console.log("Scores:", result.scores);
console.log("Summary:", result.summary);
```