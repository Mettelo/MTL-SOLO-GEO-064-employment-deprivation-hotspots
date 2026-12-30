# Validation evidence

Populate test_results.csv with actual outcomes; keep independent spot-check files and test outputs. Map deciles and cluster IDs; rank clusters by count of flagged LSOAs, then declared deterministic tie-break (e.g. smallest code). Verify five joins and test adjacency manually.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Key/decile integrity | Check uniqueness, 1–10 and missing labels. | No duplicate; invalid/missing not silently mapped. |
| T2 — Spatial join | Audit five source codes/deciles and geometry validity. | Exact agreement or logged blocker. |
| T3 — Adjacency logic | Synthetic simple polygons sharing edge, corner only, or separated; check five actual neighbour pairs. | Only edge-sharing connects; same cluster transitive. |
| T4 — Component conservation | Sum component sizes and check each flagged code. | Each appears once; totals equal. |
| T5 — Rerun | Repeat from frozen data and adjacency rule. | Same assignments and rankings. |
