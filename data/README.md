# Data acquisition — MTL-SOLO-GEO-064

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate. **New to geospatial data?** Follow the [beginner walkthrough](DOWNLOAD_GUIDE.md#beginner-walkthrough--get-the-exact-data-into-qgis) in order: required files, publisher download actions, extraction, QGIS import and checks.


1. **[English Indices of Deprivation 2025](https://deprivation.communities.gov.uk/download-subset)** — Use specific local authorities, Employment Deprivation, LSOA, CSV, or download all data at https://deprivation.communities.gov.uk/download-all (CSV listed ~2.1 MB). Read glossary and confirm national employment domain decile/rank.
   - Rights: OGL v3 except otherwise noted; credit publisher.
2. **[ONS LSOA 2021 boundaries](https://ckan.publishing.service.gov.uk/dataset/lower-layer-super-output-areas-december-2021-boundaries-ew-bgc-v5)** — Download GeoPackage or Shapefile, filter to scoped codes; use correct 2021 boundary vintage.
   - Rights: ONS OGL with OS required attribution; https://www.ons.gov.uk/methodology/geography/licences

## Data grain and expected fields
LSOA code, local authority, employment deprivation decile, rank and score if available, geometry. Confirm rank direction and definition in publisher notes.

One English LAD or two adjacent LADs; 2025 employment deprivation domain (not overall IMD); 2021 LSOA codes/boundaries; national most-deprived decile 1; edge-sharing adjacency.

## Capture provenance
Save local original files without altering them. Record exact downloaded URL, date, edition, SHA-256 (e.g. `sha256sum filename` or Windows `Get-FileHash filename -Algorithm SHA256`), size, record count, licence, attribution and observed column mapping in [manifest](metadata/SOURCE_MANIFEST.md). No raw data bundled with this challenge; provider-listed download navigation has been checked but binaries/schema not executed. Prefer links and acquisition instructions over redistributing third-party records. If any source terms or version differ, document and resolve before publishing.

See [first steps](../project/GETTING_STARTED.md).


### Direct access and exact file selection

- **[IoD 2025 File 7 CSV (all domains)](https://assets.publishing.service.gov.uk/media/691ded56d140bbbaa59a2a7d/File_7_IoD2025_All_Ranks_Scores_Deciles_Population_Denominators.csv)** — Corrected v2 publisher-listed all ranks, scores, deciles and denominators; 9.44 MB.
- **[IoD File 2 Excel alternative](https://assets.publishing.service.gov.uk/media/691decfae39a085bda43efcd/File_2_IoD2025_Domains_of_Deprivation.xlsx)** — Use corrected workbook, Domains of deprivation; only required if File 7 unavailable.
- **[ONS LSOA 2021 BGC V5](https://open-geography-portalx-ons.hub.arcgis.com/datasets/ons::lower-layer-super-output-areas-december-2021-boundaries-ew-bgc-v5-2)** — Official portal linked from catalogue; Download > GeoPackage or Shapefile. If unavailable search exact title at ONS Open Geography Portal.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.
