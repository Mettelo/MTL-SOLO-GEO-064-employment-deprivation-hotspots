# Practical implementation walkthrough — Employment Deprivation Hotspot Analysis

One recommended route that a recent bootcamp graduate can follow. The snippets are setup/inspection hints, not a finished analysis. The required deliverables and acceptance gates in the specification remain authoritative.

## 1. Confirm scope
Default: City of Doncaster (one LAD); use published 2025 employment domain, national decile 1 = most deprived.

## 2. Acquire actual data
- **[IoD 2025 File 7 CSV (all domains)](https://assets.publishing.service.gov.uk/media/691ded56d140bbbaa59a2a7d/File_7_IoD2025_All_Ranks_Scores_Deciles_Population_Denominators.csv)** — Corrected v2 publisher-listed all ranks, scores, deciles and denominators; 9.44 MB.
- **[IoD File 2 Excel alternative](https://assets.publishing.service.gov.uk/media/691decfae39a085bda43efcd/File_2_IoD2025_Domains_of_Deprivation.xlsx)** — Use corrected workbook, Domains of deprivation; only required if File 7 unavailable.
- **[ONS LSOA 2021 BGC V5](https://open-geography-portalx-ons.hub.arcgis.com/datasets/ons::lower-layer-super-output-areas-december-2021-boundaries-ew-bgc-v5-2)** — Official portal linked from catalogue; Download > GeoPackage or Shapefile. If unavailable search exact title at ONS Open Geography Portal.

Use the original official landing pages in [data acquisition guide](../data/README.md) as fallbacks. Retain raw files in data/raw, record exact URL and SHA-256 and observed schema in [source manifest](../data/metadata/SOURCE_MANIFEST.md). Publisher listings have been checked; the downloads and workflows have not been executed here. Report any blocker; never make up missing data.

## 3. Build in this sequence

### Step 1
Load File 7 in LibreOffice/pandas, select observed LSOA 2021 code, local authority name/code and Employment Deprivation Decile, not overall IMD or Income Deprivation. Confirm code uniqueness and valid 1–10 range; filter Doncaster using official LAD code/name from File 7.

### Step 2
Open ONS 2021 LSOA layer in QGIS; Join attributes by field value using LSOA code. Keep codes without matching geometry in separate errors list. Extract study area and decile 1 polygons, repair invalid geometries with Fix geometries while recording changes; reproject to EPSG:27700.

### Step 3
Recommended Python route: install geopandas, shapely, networkx; read the selected GeoPackage with `gpd.read_file`. Use `gdf.sindex.query` for candidate intersections; for distinct flagged polygons with shared boundary, evaluate their boundary intersection length. Define shared edge > 0.01 m (illustrative tolerance, assess at source precision), not a corner. Add undirected edges only for qualifying pairs; add every flagged code as node even if isolated.

### Step 4
Use `nx.connected_components` to find transitive groups. Assign stable IDs by smallest LSOA code, rank by number of codes descending then smallest code. Join IDs back to polygons; map deciles and priority components, label boundary effects. Validate a synthetic edge/corner fixture plus five actual adjacency pairs visually in QGIS.

### Step 5
Export GeoPackage, clusters CSV, map; compare flagged count to sum of cluster counts, report missing deciles and boundary limitations. No need to implement statistical hotspot significance.


## 4. Completion checkpoint

One employment-domain decile joins to its actual LSOA polygon; two example polygons sharing an edge are distinguished from polygons touching at a corner.

## 5. Before handing over

- Work through [required acceptance tests](ACCEPTANCE_CRITERIA.md) and record actual outcomes in [test outcomes CSV](../docs/03-validation/test_results.csv).
- Produce each [deliverable](DELIVERABLES.md), report all [metrics](SUCCESS_METRICS.md), and show conclusions with measured evidence. No synthetic numbers are dataset findings.
- Save reproducible steps, editable code/report/project, versions, exact commands or GUI actions, evidence paths and validation. Any blocked data, licence, runtime, or calculation must be labelled visibly.
- Complete [final submission](../submission/FINAL_SUBMISSION.md) with tag and reviewer access.
