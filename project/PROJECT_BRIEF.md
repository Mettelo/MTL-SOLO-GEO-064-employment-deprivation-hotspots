# Project brief — MTL-SOLO-GEO-064

**Employment Deprivation Hotspot Analysis** | Geospatial Analytics | 10–14 days | Intermediate | Solo

## Commission
A programme manager wants to target further outreach research where high employment deprivation is geographically concentrated.

Stakeholder: Local employment support programme manager. Decision: Which connected neighbourhood clusters should be investigated first for outreach?

## Scope
One English LAD or two adjacent LADs; 2025 employment deprivation domain (not overall IMD); 2021 LSOA codes/boundaries; national most-deprived decile 1; edge-sharing adjacency.

## Required questions
1. Which neighbourhoods are nationally most deprived on the employment domain?
2. Which form connected clusters within the scope?
3. Which clusters should be investigated for outreach and what evidence is missing?

## Core requirements
- R1: Freeze the scope, source versions, data grain, definitions and eligibility rules; Select a clear authority scope and employment domain only; verify national decile definition and distinguish scores/ranks.
- R2: Join by LSOA code and audit missing/duplicate codes. Fix or document invalid polygons; preserve source geometry separately.
- R3: Mark national decile 1; define rook adjacency (shared edge length greater than declared small tolerance, not corner-touch), compute connected components among flagged polygons. Include singletons as clusters.
- R4: Map deciles and cluster IDs; rank clusters by count of flagged LSOAs, then declared deterministic tie-break (e.g. smallest code). Verify five joins and test adjacency manually.
- R5: Recommend up to three clusters for investigation; count neighbourhoods, not affected people, and avoid causal claims.

## Data
1. **[English Indices of Deprivation 2025](https://deprivation.communities.gov.uk/download-subset)** — Use specific local authorities, Employment Deprivation, LSOA, CSV, or download all data at https://deprivation.communities.gov.uk/download-all (CSV listed ~2.1 MB). Read glossary and confirm national employment domain decile/rank.
   - Rights: OGL v3 except otherwise noted; credit publisher.
2. **[ONS LSOA 2021 boundaries](https://ckan.publishing.service.gov.uk/dataset/lower-layer-super-output-areas-december-2021-boundaries-ew-bgc-v5)** — Download GeoPackage or Shapefile, filter to scoped codes; use correct 2021 boundary vintage.
   - Rights: ONS OGL with OS required attribution; https://www.ons.gov.uk/methodology/geography/licences

## Output contract
outputs/employment_clusters.gpkg: lsoa_code,employment_decile,priority_flag,cluster_id; outputs/cluster_summary.csv: cluster_id,lsoa_count,rank; outputs/hotspot_map.png.

## Acceptance and handover
- **D1 — Discovery and governance:** scope, source manifest and adjacency definition
- **D2 — Implementation:** analysis/hotspots.qgz + reproducible workflow or analysis/hotspots.py
- **D3 — Measured results:** outputs/employment_clusters.gpkg, cluster_summary.csv, hotspot_map.png
- **D4 — Validation:** test results and five spatial spot checks
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Join completeness | Matched LSOAs / scoped LSOAs; all unmatched accounted for. |
| K2 | Decile 1 share | Decile 1 / LSOAs with known employment decile; report counts separately. |
| K3 | Cluster size | Number of flagged LSOAs per connected component; component totals equal flagged count. |
| K4 | Priority ranking | Three largest eligible components with ties declared; no population estimates. |

No individual-level deprivation or eligibility decisions, causal effects, official hotspot designation or statistical-significance claim; clusters bounded by study geography.

See [criteria](ACCEPTANCE_CRITERIA.md), [rubric](ASSESSMENT_RUBRIC.md), [getting started](GETTING_STARTED.md).
