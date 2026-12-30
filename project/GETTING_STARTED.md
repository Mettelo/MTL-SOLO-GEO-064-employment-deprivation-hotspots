# Getting started — Employment Deprivation Hotspot Analysis

This pathway is for a recent graduate or bootcamp participant. It provides directions, not an implemented solution.

## Before starting

Read [README](../README.md), [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create your delivery repository and record master commit. QGIS and/or Python GeoPandas/Shapely, NetworkX optional; project CRS EPSG:27700 for shared edge length. If using Python, create an environment with `python -m venv .venv`, activate it for your OS, install the chosen packages and pin tested versions; if using GUI software, record version and reproducible processing or refresh steps. Learning resources: <https://geopandas.org/en/stable/docs/user_guide/mergingdata.html> · <https://networkx.org/documentation/stable/reference/algorithms/component.html>.

## First session (30–90 minutes excluding downloads/install)

**Before downloading:** use the [beginner data-to-QGIS walkthrough](../data/DOWNLOAD_GUIDE.md#beginner-walkthrough--get-the-exact-data-into-qgis) for exact required datasets, fallback routes, formats, file locations and opening steps.

1. **[English Indices of Deprivation 2025](https://deprivation.communities.gov.uk/download-subset)** — Use specific local authorities, Employment Deprivation, LSOA, CSV, or download all data at https://deprivation.communities.gov.uk/download-all (CSV listed ~2.1 MB). Read glossary and confirm national employment domain decile/rank.
   - Rights: OGL v3 except otherwise noted; credit publisher.
2. **[ONS LSOA 2021 boundaries](https://ckan.publishing.service.gov.uk/dataset/lower-layer-super-output-areas-december-2021-boundaries-ew-bgc-v5)** — Download GeoPackage or Shapefile, filter to scoped codes; use correct 2021 boundary vintage.
   - Rights: ONS OGL with OS required attribution; https://www.ons.gov.uk/methodology/geography/licences

Open actual files, compare headers to publisher notes, record grain/units and observed row counts in [source manifest](../data/metadata/SOURCE_MANIFEST.md). **Checkpoint:** Identify a real LSOA code and employment deprivation decile, and join it to an ONS polygon.

### Direct access and exact file selection

- **[IoD 2025 File 7 CSV (all domains)](https://assets.publishing.service.gov.uk/media/691ded56d140bbbaa59a2a7d/File_7_IoD2025_All_Ranks_Scores_Deciles_Population_Denominators.csv)** — Corrected v2 publisher-listed all ranks, scores, deciles and denominators; 9.44 MB.
- **[IoD File 2 Excel alternative](https://assets.publishing.service.gov.uk/media/691decfae39a085bda43efcd/File_2_IoD2025_Domains_of_Deprivation.xlsx)** — Use corrected workbook, Domains of deprivation; only required if File 7 unavailable.
- **[ONS LSOA 2021 BGC V5](https://open-geography-portalx-ons.hub.arcgis.com/datasets/ons::lower-layer-super-output-areas-december-2021-boundaries-ew-bgc-v5-2)** — Official portal linked from catalogue; Download > GeoPackage or Shapefile. If unavailable search exact title at ONS Open Geography Portal.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

## Practical tool instructions

### Recommended starting choice
Default: City of Doncaster (one LAD); use published 2025 employment domain, national decile 1 = most deprived.

### First five practical steps
1. Load File 7 in LibreOffice/pandas, select observed LSOA 2021 code, local authority name/code and Employment Deprivation Decile, not overall IMD or Income Deprivation. Confirm code uniqueness and valid 1–10 range; filter Doncaster using official LAD code/name from File 7.
2. Open ONS 2021 LSOA layer in QGIS; Join attributes by field value using LSOA code. Keep codes without matching geometry in separate errors list. Extract study area and decile 1 polygons, repair invalid geometries with Fix geometries while recording changes; reproject to EPSG:27700.
3. Recommended Python route: install geopandas, shapely, networkx; read the selected GeoPackage with `gpd.read_file`. Use `gdf.sindex.query` for candidate intersections; for distinct flagged polygons with shared boundary, evaluate their boundary intersection length. Define shared edge > 0.01 m (illustrative tolerance, assess at source precision), not a corner. Add undirected edges only for qualifying pairs; add every flagged code as node even if isolated.
4. Use `nx.connected_components` to find transitive groups. Assign stable IDs by smallest LSOA code, rank by number of codes descending then smallest code. Join IDs back to polygons; map deciles and priority components, label boundary effects. Validate a synthetic edge/corner fixture plus five actual adjacency pairs visually in QGIS.
5. Export GeoPackage, clusters CSV, map; compare flagged count to sum of cluster counts, report missing deciles and boundary limitations. No need to implement statistical hotspot significance.

**Stop-and-check:** One employment-domain decile joins to its actual LSOA polygon; two example polygons sharing an edge are distinguished from polygons touching at a corner.

[Dedicated walkthrough](PRACTICAL_WALKTHROUGH.md).

## Day 1–2 — Discovery

Select a clear authority scope and employment domain only; verify national decile definition and distinguish scores/ranks.

Write scope and decision in `docs/01-discovery/requirements.md`. Freeze One English LAD or two adjacent LADs; 2025 employment deprivation domain (not overall IMD); 2021 LSOA codes/boundaries; national most-deprived decile 1; edge-sharing adjacency. Before building, record actual source keys and field map, exclusions and KPI definitions. Required questions:

1. Which neighbourhoods are nationally most deprived on the employment domain?
2. Which form connected clusters within the scope?
3. Which clusters should be investigated for outreach and what evidence is missing?

## Days 2–5 — Build

Join by LSOA code and audit missing/duplicate codes. Fix or document invalid polygons; preserve source geometry separately.

Mark national decile 1; define rook adjacency (shared edge length greater than declared small tolerance, not corner-touch), compute connected components among flagged polygons. Include singletons as clusters.

Save each transformation or GUI processing step in a rerunnable file/process. Make a tiny sample work before full scope; record actual defects and decisions. Core output contract: outputs/employment_clusters.gpkg: lsoa_code,employment_decile,priority_flag,cluster_id; outputs/cluster_summary.csv: cluster_id,lsoa_count,rank; outputs/hotspot_map.png.

## Days 5–8 — Validate

Map deciles and cluster IDs; rank clusters by count of flagged LSOAs, then declared deterministic tie-break (e.g. smallest code). Verify five joins and test adjacency manually.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Key/decile integrity | Check uniqueness, 1–10 and missing labels. | No duplicate; invalid/missing not silently mapped. |
| T2 — Spatial join | Audit five source codes/deciles and geometry validity. | Exact agreement or logged blocker. |
| T3 — Adjacency logic | Synthetic simple polygons sharing edge, corner only, or separated; check five actual neighbour pairs. | Only edge-sharing connects; same cluster transitive. |
| T4 — Component conservation | Sum component sizes and check each flagged code. | Each appears once; totals equal. |
| T5 — Rerun | Repeat from frozen data and adjacency rule. | Same assignments and rankings. |

Do not mark tests as passed without real evidence. Log failing/blocked checks, fixes and retest. Independently check five examples using source data or separate calculations. Report all metrics:

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Join completeness | Matched LSOAs / scoped LSOAs; all unmatched accounted for. |
| K2 | Decile 1 share | Decile 1 / LSOAs with known employment decile; report counts separately. |
| K3 | Cluster size | Number of flagged LSOAs per connected component; component totals equal flagged count. |
| K4 | Priority ranking | Three largest eligible components with ties declared; no population estimates. |

## Final days — Handover

Recommend up to three clusters for investigation; count neighbourhoods, not affected people, and avoid causal claims.

- **D1 — Discovery and governance:** scope, source manifest and adjacency definition
- **D2 — Implementation:** analysis/hotspots.qgz + reproducible workflow or analysis/hotspots.py
- **D3 — Measured results:** outputs/employment_clusters.gpkg, cluster_summary.csv, hotspot_map.png
- **D4 — Validation:** test results and five spatial spot checks
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

Use [rubric](ASSESSMENT_RUBRIC.md), [submission guide](../submission/SUBMISSION_GUIDE.md). Timebox within 10–14 days. Re-run or refresh from frozen inputs and check evidence path links.

## Troubleshooting and limits

If a download changes, navigate from the publisher landing page, record the new release and request scope approval rather than substituting fabricated data. If names differ, inspect and record the actual schema. If units/keys/rights cannot be verified, stop that affected calculation and log BLOCKED. Use a local free equivalent where possible. No individual-level deprivation or eligibility decisions, causal effects, official hotspot designation or statistical-significance claim; clusters bounded by study geography.

**Interpretation example (not project results):** Illustrative: A shares edge with B, B with C; three decile-1 LSOAs form one component even if A and C do not touch.
