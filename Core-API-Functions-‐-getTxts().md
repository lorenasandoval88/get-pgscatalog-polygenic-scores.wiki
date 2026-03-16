## getTxts()

### Purpose

Fetches and parses PGS Catalog scoring files by ID, with automatic caching (IndexedDB via localforage).

### What it does:
Accepts an array of PGS IDs
Checks local cache for each ID
If not cached: fetches the .txt.gz file from PGS Catalog FTP, decompresses, parses, and caches it
Runs cache eviction to stay under 300 MB limit
Returns an array of parsed score objects


The function prioritizes **cached trait-linked score data** stored in  
`pgs:scores-per-trait-summary`. If the cache is missing or `forceRefresh` is enabled, the function rebuilds the dataset using the trait summary cache and the `loadScores()` function.

---

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `forceRefresh` | boolean | `false` | Ignore cached results and rebuild the dataset |
| `maxTraits` | number | `Infinity` | Limit the number of traits processed |

---

## Example

### Load scores grouped by trait

```javascript
const sdk = await import("https://lorenasandoval88.github.io/get-pgscatalog-scores/dist/sdk.mjs");

// Fetch scoring files for two PGS IDs
const scores = await sdk.getTxts(["PGS000001", "PGS000050"]);

// Access the first score's data
console.log(scores[0].meta.trait_reported);  // e.g., "Coronary artery disease"
console.log(scores[0].cols);                  // Column headers
console.log(scores[0].dt.length);             // Number of variants
```

## Example Result
```
{
  id: "PGS000001",           // PGS ID
  txt: "...",                // Raw file content
  meta: {                    // Parsed header metadata
    pgs_id: "PGS000001",
    trait_reported: "...",
    // ...other #key=value pairs
  },
  cols: ["rsID", "chr_name", "chr_position", "effect_allele", "effect_weight", ...],
  dt: [                      // Parsed data rows
    ["rs123", "1", 12345, "A", 0.0023, ...],
    ...
  ],
  cachedAt: 1710612345678    // Cache timestamp
}
```

## Related Functions

| Function | Purpose |
|---|---|
| `loadScores()` | Retrieve full metadata for specific PGS IDs |
| `getTraitToPgsIdsFromTraitSummary()` | Extract trait → PGS ID mapping from trait summary |
| `getStoredScoreSummary()` | Retrieve cached summary datasets |
| `loadTraitStats()` | Build the trait summary cache required by this function |

---

## Workflow

When `getScoresPerTrait()` runs, it performs the following steps:

1. **Check cache**
   - Reads cached dataset `pgs:scores-per-trait-summary`

2. **Return cache if available**
   - If cache exists and `forceRefresh` is `false`, return cached result

3. **Load trait summary**
   - Retrieve cached trait summary (`pgs:trait-summary`)

4. **Extract trait → PGS ID mapping**
   - Use `getTraitToPgsIdsFromTraitSummary()`

5. **Retrieve scores per trait**
   - For each trait:
     - Retrieve associated PGS IDs
     - Call `loadScores()` to load full score metadata

6. **Build trait-linked dataset**

   - trait → pgs_ids → score metadata → summary

7. **Store results**
   - Save dataset in LocalForage cache

8. **Return results**

---

## Key Features

- Links **traits to their associated polygenic scores**
- Uses **existing cached datasets when possible**
- Supports **incremental trait processing with `maxTraits`**
- Enables **trait-level exploration of PGS metadata**
- Automatically builds **summary statistics for each trait**
- Stores results in **LocalForage persistent cache**

The limitStorage function is a cache eviction manager for LocalForage (IndexedDB) storage. Here's what it does:

Scans all stored entries with the pgs:id- key prefix, tallying their byte sizes.
Exits early if the total is under the 300 MB cap (MAX_PGS_CACHE_BYTES).
If over the limit, it evicts entries in this priority order:
First: entries whose PGS IDs are not in the current request (stale/unneeded cache) — oldest first.
Then (only if still over): entries whose IDs are in the current request — oldest first.
Stops evicting as soon as total storage drops below 300 MB.
In short: it keeps the IndexedDB cache from exceeding 300 MB by preferentially removing old, unrequested PGS score files before touching currently-needed ones.


