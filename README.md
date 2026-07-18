# Tech Stack Recommender

**Project 3 — AI Recommendation Logic**
DecodeLabs Industrial Training Kit (Batch 2026)

A content-based recommendation engine that maps a user's raw skills to the most
relevant tech career roles — built from scratch using **TF-IDF weighting** and
**Cosine Similarity**, no external ML libraries required.

## How it works

The engine follows a 4-step ranking pipeline:

1. **Ingestion** — capture at least 3 user skills
2. **Scoring** — vectorize skills into a shared TF-IDF space, compute cosine similarity
   against every job role
3. **Sorting** — rank roles by similarity score, descending
4. **Filtering** — return the Top-N most relevant matches

It also handles the **cold start problem**: if a user's skills don't exist in the
vocabulary, it falls back to a trending/default list instead of returning nothing.

## Files

| File | Description |
|---|---|
| `Tech_Stack_Recommender.ipynb` | Full notebook — dataset, TF-IDF, cosine similarity, pipeline, demo runs |
| `raw_skills.csv` | Dataset mapping job roles to their associated skill tags |

## Example

```python
recommend(["Python", "Cloud Computing", "Automation"], top_n=3)
```

Returns the 3 job roles whose skill profiles most closely align with the input.

## Tech Stack

- Python
- Pandas
- Core math (no sklearn/numpy dependency for the TF-IDF/cosine logic — built from
  first principles)

## Author

Maha Tariq — [GitHub](https://github.com/Maha-Tariq15)
