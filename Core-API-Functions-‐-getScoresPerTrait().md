## getScoresPerTrait()

Retrieve **polygenic scores grouped by trait** using cached trait summaries and score metadata.

This function links **traits → associated PGS IDs → full score metadata**, allowing applications to explore polygenic scores by phenotype.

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
const result = await sdk.getScoresPerTrait();

console.log(result.scoresPerTrait);
```

### Limit number of traits processed

```
const result = await sdk.getScoresPerTrait({
  maxTraits: 10
});

console.log(result.scoresPerTrait);
```

## Example Result
```
{
  "savedAt": "2026-03-04T21:40:00Z",
  "processedTraits": 100,
  "totalTraitEntries": 1727,
  "scoresPerTrait": {
    "Breast cancer": {
      "pgs_ids": ["PGS000001", "PGS000123"],
      "scores": [...],
      "summary": {
        "totalScores": 2,
        "uniqueTraits": 1
      }
    }
  }
}
```