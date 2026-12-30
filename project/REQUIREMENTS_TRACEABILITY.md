# Requirements traceability — MTL-SOLO-GEO-064

| Requirement | Deliverable | Gate | Test/evidence |
|---|---|---|---|
| R1 — Freeze the scope, source versions, data grain, definitions and eligibility rules; Select a clear authority scope and employment domain only; verify national decile definition and distinguish scores/ranks. | D1 | AC1 | T1 plus artefact |
| R2 — Join by LSOA code and audit missing/duplicate codes. Fix or document invalid polygons; preserve source geometry separately. | D2 | AC2 | T2 plus artefact |
| R3 — Mark national decile 1; define rook adjacency (shared edge length greater than declared small tolerance, not corner-touch), compute connected components among flagged polygons. Include singletons as clusters. | D2 | AC2 | T3 plus artefact |
| R4 — Map deciles and cluster IDs; rank clusters by count of flagged LSOAs, then declared deterministic tie-break (e.g. smallest code). Verify five joins and test adjacency manually. | D3 | AC3 | T4 plus artefact |
| R5 — Recommend up to three clusters for investigation; count neighbourhoods, not affected people, and avoid causal claims. | D5 | AC5 | T5 plus artefact |

D4 includes all tests, D6 evidence index. Record deviations and impacted metrics before final submission.
