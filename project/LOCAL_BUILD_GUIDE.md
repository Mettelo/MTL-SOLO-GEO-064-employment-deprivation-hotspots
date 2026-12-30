# Local build and reproducibility

QGIS and/or Python GeoPandas/Shapely, NetworkX optional; project CRS EPSG:27700 for shared edge length.

1. **Explore and scope:** Select a clear authority scope and employment domain only; verify national decile definition and distinguish scores/ranks.
2. **Prepare data:** Join by LSOA code and audit missing/duplicate codes. Fix or document invalid polygons; preserve source geometry separately.
3. **Build and analyse:** Mark national decile 1; define rook adjacency (shared edge length greater than declared small tolerance, not corner-touch), compute connected components among flagged polygons. Include singletons as clusters.
4. **Evaluate and validate:** Map deciles and cluster IDs; rank clusters by count of flagged LSOAs, then declared deterministic tie-break (e.g. smallest code). Verify five joins and test adjacency manually.
5. **Recommend and hand over:** Recommend up to three clusters for investigation; count neighbourhoods, not affected people, and avoid causal claims.

## Local setup
Record OS, software version, packages tested, input file locators and paths. Python: isolated virtual environment, tested requirements, run commands and separate evaluation/check command. GUI: save editable file and document menu actions/processing model, refresh settings and exports. No paid dependencies required. Store raw data ignored, preserve input hashes.

## Output contract
outputs/employment_clusters.gpkg: lsoa_code,employment_decile,priority_flag,cluster_id; outputs/cluster_summary.csv: cluster_id,lsoa_count,rank; outputs/hotspot_map.png.

## Clean rerun and recovery
Re-run from frozen input using documented commands. Missing inputs or schema changes must fail visibly; log exception, fix and retest. Never silently replace data or tune on final test labels. Record actual execution time and any blockers.


## Recommended actual implementation route

Follow [practical walkthrough](PRACTICAL_WALKTHROUGH.md) for precise tool steps, inspection commands and checkpoints.
