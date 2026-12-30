# Download and access guide — MTL-SOLO-GEO-064-employment-deprivation-hotspots

Reviewed 30 December 2026. Start here **before writing any analysis or modelling code**. Use the approved dataset/edition and complete the main README's scope and deliverables; these are acquisition options, not new projects.

## Recommended approach

Use File 7 CSV or File 2 XLSX, not both concatenated. For smaller download use the official subset UI selecting Employment Deprivation and chosen LAD(s); confirm rank/decile and 2021 LSOA codes. For boundaries open GeoPackage resource link then click Download, or connect to published feature service in QGIS and save filtered polygons locally. Check one polygon per LSOA, rank direction (1 most deprived) and adjacent boundary validity.

## Download options

| Option | Clickable download or source | Type |
|---|---|---|
| 1 | [Corrected File 7 CSV](https://assets.publishing.service.gov.uk/media/691ded56d140bbbaa59a2a7d/File_7_IoD2025_All_Ranks_Scores_Deciles_Population_Denominators.csv) | File, export or API endpoint |
| 2 | [Corrected File 2 XLSX](https://assets.publishing.service.gov.uk/media/691decfae39a085bda43efcd/File_2_IoD2025_Domains_of_Deprivation.xlsx) | File, export or API endpoint |
| 3 | [Deprivation subset downloader](https://deprivation.communities.gov.uk/download-subset) | File, export or API endpoint |
| 4 | [LSOA boundary GeoPackage resource](https://ckan.publishing.service.gov.uk/dataset/lower-layer-super-output-areas-december-2021-boundaries-ew-bgc-v5/resource/87b6d952-8521-4e07-ad03-39c4df488326) | Navigation / alternative |
| 5 | [Official boundary feature service](https://services1.arcgis.com/ESMARspQHYMw9BZ9/arcgis/rest/services/Lower_layer_Super_Output_Areas_December_2021_Boundaries_EW_BGC_V5/FeatureServer) | File, export or API endpoint |

Use the file links rather than downloading the entire source repository. Alternatives are publisher sources or official catalogue routes for the **same data** unless the project already states a bounded fallback. They are not interchangeable editions. Do not obtain an unrelated dataset from an unverified repost. Source links/metadata were identified in the publisher listing or prior project source register; constructed ArcGIS exports and binary endpoints have not been end-to-end downloaded in this review. If a link fails, follow its publisher page, record the exact actual file and report unresolved failures. A web crawler being unable to read a binary is not proof it is unavailable in a browser.

## Beginner walkthrough — get the exact data into QGIS

### Common download and opening steps (no coding required)

1. Install [QGIS LTR](https://qgis.org/download/) if not already installed. On your computer, open your project folder and create `data/raw/` and `data/processed/` if they do not exist. The filenames below are suggested local names, not guaranteed publisher filenames; record original name and edition in the [source manifest](metadata/SOURCE_MANIFEST.md).
2. Click the first route for **each required input**. When it opens a ZIP, save it, then right-click → Extract All (Windows) or double-click the ZIP (macOS). For a Shapefile, keep the .shp, .shx, .dbf and .prj files together in the extracted folder. Never try to open a ZIP as a CSV.
3. QGIS → Layer → Add Layer → Add Vector Layer → File → Browse to the .gpkg (or .shp) → Add. Where a GeoPackage contains several layers, choose those identified below. Right-click a layer → Open Attribute Table to confirm it has records.
4. For a feature-service fallback: QGIS → Data Source Manager → ArcGIS REST Server (called ArcGIS Feature Server in some versions) → New → paste the service URL → OK → Connect → choose the listed feature layer → Add. Right-click layer → Export → Save Features As → GeoPackage. Select or filter study-area features before exporting where feasible; tick Save only selected features if you made a selection. If the service is inaccessible, return to the catalogue route; do not use a map screenshot or tile as analytical geometry.
5. If the direct file opens an HTML error or is empty, use the alternative route beside it. For a CSV that opens as text in the browser, save the actual CSV, not a web page. If national files are large, use offered local-area downloads, or filter and save a local subset in QGIS; national downloads may still be necessary depending on the source. Do not upload bulk source data to GitHub unless the licence allows it and Mettelo has approved redistribution.

**Required inputs (two downloads):**

| Input | Exact route and file choice | Suggested local name |
|---|---|---|
| Employment deprivation by 2021 LSOA | [Corrected IoD 2025 File 7 CSV](https://assets.publishing.service.gov.uk/media/691ded56d140bbbaa59a2a7d/File_7_IoD2025_All_Ranks_Scores_Deciles_Population_Denominators.csv) → if unavailable use [File 2 XLSX](https://assets.publishing.service.gov.uk/media/691decfae39a085bda43efcd/File_2_IoD2025_Domains_of_Deprivation.xlsx) or [official subset tool](https://deprivation.communities.gov.uk/download-subset), choose Employment Deprivation, LSOA, City of Doncaster (or the agreed adjacent LADs), CSV. Use one route, not three combined. | `data/raw/iod_2025.csv` (or original XLSX) |
| 2021 LSOA polygon boundaries | [Official GeoPackage resource](https://ckan.publishing.service.gov.uk/dataset/lower-layer-super-output-areas-december-2021-boundaries-ew-bgc-v5/resource/87b6d952-8521-4e07-ad03-39c4df488326) → click the resource Download link. If unavailable use [ONS Open Geography Portal dataset](https://open-geography-portalx-ons.hub.arcgis.com/datasets/ons::lower-layer-super-output-areas-december-2021-boundaries-ew-bgc-v5-2), Download → GeoPackage or Shapefile. Third route: [official feature service](https://services1.arcgis.com/ESMARspQHYMw9BZ9/arcgis/rest/services/Lower_layer_Super_Output_Areas_December_2021_Boundaries_EW_BGC_V5/FeatureServer). Use BGC V5 2021 LSOA polygons, not wards or 2011 LSOAs. | `data/raw/lsoa_2021.gpkg` |

**What to do in QGIS before analysis**

1. Open IoD data in Excel/LibreOffice. Select LSOA code, LAD code/name and Employment Deprivation Decile. Filter Doncaster (default) and retain the national decile values, with 1 being most deprived. Save a working CSV; confirm unique LSOA codes and decile values from 1 to 10.
2. Load the LSOA polygon file via Add Vector Layer. Add the working table as Delimited Text Layer → No geometry. Use Processing Toolbox → Join attributes by field value with actual LSOA code fields. Keep only the agreed area for the working output but separately reconcile any scoped table codes without geometry; do not treat null deciles as zero.
3. Save matched polygons as `data/processed/employment_lsoa.gpkg`. Use Fix geometries where necessary, documenting changes, and Reproject layer to EPSG:27700 before calculating shared edge length.
4. Data check: inspect five LSOA codes and compare their employment deciles to source records; confirm unique matched polygons and account for unmatched/invalid records. Proceed to the [getting-started instructions](../project/GETTING_STARTED.md) for decile 1 and edge-sharing cluster analysis.

**Before moving on:** check off every required input in the [source manifest](metadata/SOURCE_MANIFEST.md), including acquisition route, source vintage, file size, attribution and the first successful data check. For menu help see the [QGIS training manual](https://docs.qgis.org/latest/en/docs/training_manual/) and [join tool reference](https://doc.qgis.org/3.44/en/docs/user_manual/processing_algs/qgis/vectorgeneral.html). These routes are publisher-listed or official export/service routes; this guide does not claim that each binary download has been tested. If all official routes fail, stop and report the exact link, error and file needed to Mettelo rather than choosing unrelated data.

## How to save a file (Windows, macOS, Linux)

1. Make `data/raw/` in your local project. Click a direct file link; if it opens a CSV/JSON in the browser, use Save As (not Save Webpage HTML). On GitHub file view use Download raw file; on Hugging Face use a /resolve/ link instead of the preview.
2. If the browser is unreliable, use terminal in repository root. Example (replace URL and extension with the required file; on Windows use curl.exe):

```sh
curl -L --fail --retry 3 -o "data/raw/source-file.ext" "PASTE_EXACT_FILE_URL_HERE"
```

For a partial **large** transfer, when server supports byte ranges, use the same URL and destination with `curl -L --fail --retry 3 -C - -o "data/raw/source-file.ext" "PASTE_EXACT_FILE_URL_HERE"`. If the server declines Range, retry from scratch; do not append mismatched editions. Check disk space before downloading or unzipping. Streaming/chunking is not a guarantee of reduced network traffic.
3. Confirm the file is not a login page or error HTML. A ZIP should open in an archive utility, ODS/XLSX in Calc/Excel, Parquet with DuckDB/pandas, CSV/JSON with a preview/parser. Record filename, observed size, acquisition date, source revision, hash and actual fields in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
4. Complete the **data readiness gate**: open at least five records or source cells; document grain, actual fields and units, scope, duplicate/missing/suppression checks and counts after filtering. If lookup or join needed, prove the actual key and compare row counts. Do not proceed or hand in a blank dashboard if required data cannot be acquired; inform the reviewer with URL/error and use only a documented equivalent alternative.

## Rights and access

Use [data guidance](README.md) and [source register](SOURCE_REGISTER.md) for licence/attribution. Keep raw source files in local working storage unless redistribution is permitted and approved. The acquisition guide is not a blanket licence or a promise every server is always online. Existing locally bundled archives should be checked against upstream licence and file contents before use. Do not claim a dataset was downloaded or validated until evidence exists.
