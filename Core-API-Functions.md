Core API Functions

---

# Score Retrieval Functions

## `fetchOneScore(id)`

Fetch metadata for a **single PGS score**.

### Parameters

id : string



### Example

```javascript
const score = await sdk.fetchOneScore("PGS000001");
```

### Returns
JSON metadata describing the polygenic score.

