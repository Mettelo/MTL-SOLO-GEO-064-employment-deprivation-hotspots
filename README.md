# Employment Deprivation Hotspot Analysis

**MTL-SOLO-GEO-064 · Mettelo Solo Project · Geospatial Analytics · Intermediate · 10–14 days · One participant**

## 1. What you are building

A programme manager wants to target further outreach research where high employment deprivation is geographically concentrated.

**Stakeholder:** Local employment support programme manager (simulated professional assignment).

**Business decision:** Which connected neighbourhood clusters should be investigated first for outreach?

You will deliver a focused, reproducible prototype or analysis, not a production system. No team or paid software/service is required.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check. For a first-time QGIS user, follow the [beginner walkthrough](data/DOWNLOAD_GUIDE.md#beginner-walkthrough--get-the-exact-data-into-qgis).

- [Corrected File 7 CSV](https://assets.publishing.service.gov.uk/media/691ded56d140bbbaa59a2a7d/File_7_IoD2025_All_Ranks_Scores_Deciles_Population_Denominators.csv)
- [Corrected File 2 XLSX](https://assets.publishing.service.gov.uk/media/691decfae39a085bda43efcd/File_2_IoD2025_Domains_of_Deprivation.xlsx)



1. **[English Indices of Deprivation 2025](https://deprivation.communities.gov.uk/download-subset)** — Use specific local authorities, Employment Deprivation, LSOA, CSV, or download all data at https://deprivation.communities.gov.uk/download-all (CSV listed ~2.1 MB). Read glossary and confirm national employment domain decile/rank.
   - Rights: OGL v3 except otherwise noted; credit publisher.
2. **[ONS LSOA 2021 boundaries](https://ckan.publishing.service.gov.uk/dataset/lower-layer-super-output-areas-december-2021-boundaries-ew-bgc-v5)** — Download GeoPackage or Shapefile, filter to scoped codes; use correct 2021 boundary vintage.
   - Rights: ONS OGL with OS required attribution; https://www.ons.gov.uk/methodology/geography/licences

### Direct access and exact file selection

- **[IoD 2025 File 7 CSV (all domains)](https://assets.publishing.service.gov.uk/media/691ded56d140bbbaa59a2a7d/File_7_IoD2025_All_Ranks_Scores_Deciles_Population_Denominators.csv)** — Corrected v2 publisher-listed all ranks, scores, deciles and denominators; 9.44 MB.
- **[IoD File 2 Excel alternative](https://assets.publishing.service.gov.uk/media/691decfae39a085bda43efcd/File_2_IoD2025_Domains_of_Deprivation.xlsx)** — Use corrected workbook, Domains of deprivation; only required if File 7 unavailable.
- **[ONS LSOA 2021 BGC V5](https://open-geography-portalx-ons.hub.arcgis.com/datasets/ons::lower-layer-super-output-areas-december-2021-boundaries-ew-bgc-v5-2)** — Official portal linked from catalogue; Download > GeoPackage or Shapefile. If unavailable search exact title at ONS Open Geography Portal.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

**What to look for:** LSOA code, local authority, employment deprivation decile, rank and score if available, geometry. Confirm rank direction and definition in publisher notes.

**Scope:** One English LAD or two adjacent LADs; 2025 employment deprivation domain (not overall IMD); 2021 LSOA codes/boundaries; national most-deprived decile 1; edge-sharing adjacency.

**First checkpoint:** Identify a real LSOA code and employment deprivation decile, and join it to an ONS polygon.

Keep original files locally, document exact acquisition details and confirm rights before sharing. See [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md). Publisher listings have been reviewed; actual downloads and source schema must be confirmed by the participant before work.

## 3. Questions your work must answer

1. Which neighbourhoods are nationally most deprived on the employment domain?
2. Which form connected clusters within the scope?
3. Which clusters should be investigated for outreach and what evidence is missing?

## 4. How to complete the project

1. **Explore and scope:** Select a clear authority scope and employment domain only; verify national decile definition and distinguish scores/ranks.
2. **Prepare data:** Join by LSOA code and audit missing/duplicate codes. Fix or document invalid polygons; preserve source geometry separately.
3. **Build and analyse:** Mark national decile 1; define rook adjacency (shared edge length greater than declared small tolerance, not corner-touch), compute connected components among flagged polygons. Include singletons as clusters.
4. **Evaluate and validate:** Map deciles and cluster IDs; rank clusters by count of flagged LSOAs, then declared deterministic tie-break (e.g. smallest code). Verify five joins and test adjacency manually.
5. **Recommend and hand over:** Recommend up to three clusters for investigation; count neighbourhoods, not affected people, and avoid causal claims.

**Recommended path:** Default: City of Doncaster (one LAD); use published 2025 employment domain, national decile 1 = most deprived.

For exact software actions and first working example, follow the [Practical implementation walkthrough](project/PRACTICAL_WALKTHROUGH.md). **First successful checkpoint:** One employment-domain decile joins to its actual LSOA polygon; two example polygons sharing an edge are distinguished from polygons touching at a corner.

**Tools:** QGIS and/or Python GeoPandas/Shapely, NetworkX optional; project CRS EPSG:27700 for shared edge length.

**Learning resources:** <https://geopandas.org/en/stable/docs/user_guide/mergingdata.html> · <https://networkx.org/documentation/stable/reference/algorithms/component.html>. Read [Getting started](project/GETTING_STARTED.md) for checkpoints and troubleshooting.

## 5. What you must submit

- **D1 — Discovery and governance:** scope, source manifest and adjacency definition
- **D2 — Implementation:** analysis/hotspots.qgz + reproducible workflow or analysis/hotspots.py
- **D3 — Measured results:** outputs/employment_clusters.gpkg, cluster_summary.csv, hotspot_map.png
- **D4 — Validation:** test results and five spatial spot checks
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

See the [deliverables specification](project/DELIVERABLES.md) for exact evidence and [output contract](project/LOCAL_BUILD_GUIDE.md). An editable project/code is required; screenshots alone are insufficient.

## 6. How you know you have finished

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Join completeness | Matched LSOAs / scoped LSOAs; all unmatched accounted for. |
| K2 | Decile 1 share | Decile 1 / LSOAs with known employment decile; report counts separately. |
| K3 | Cluster size | Number of flagged LSOAs per connected component; component totals equal flagged count. |
| K4 | Priority ranking | Three largest eligible components with ties declared; no population estimates. |

Run [five required validation tests](project/ACCEPTANCE_CRITERIA.md) and document actual results. A proposed performance target is not a guaranteed outcome: a justified negative result can meet the assessment standard if the evidence is accurate.

**Worked interpretation (illustrative, not actual results):** Illustrative: A shares edge with B, B with C; three decile-1 LSOAs form one component even if A and C do not touch.

## 7. Detailed instructions

| When | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Plan and build | [Requirements](project/REQUIREMENTS_TRACEABILITY.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) · [Local build](project/LOCAL_BUILD_GUIDE.md) |
| Validate | [Success metrics](project/SUCCESS_METRICS.md) · [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [100-point rubric](project/ASSESSMENT_RUBRIC.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final submission](submission/FINAL_SUBMISSION.md) · [Contribution policy](CONTRIBUTIONS.md) |

## 8. Submit your own work

Create your own delivery repository named `MTL-SOLO-GEO-064-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, use the specified structure, record the reviewed master commit, tag `v1.0-mettelo-submission`, and submit the repository URL. Work independently and disclose assistance. Do not commit large raw datasets, confidential data or credentials.

**Scope boundary:** No individual-level deprivation or eligibility decisions, causal effects, official hotspot designation or statistical-significance claim; clusters bounded by study geography.

---
**Mettelo — Built for What’s Next**
