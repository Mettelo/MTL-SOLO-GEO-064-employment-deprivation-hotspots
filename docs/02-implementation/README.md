# Implementation evidence

Save method decisions, configuration and data/metric dictionary. Join by LSOA code and audit missing/duplicate codes. Fix or document invalid polygons; preserve source geometry separately.

Mark national decile 1; define rook adjacency (shared edge length greater than declared small tolerance, not corner-touch), compute connected components among flagged polygons. Include singletons as clusters.

Contract: outputs/employment_clusters.gpkg: lsoa_code,employment_decile,priority_flag,cluster_id; outputs/cluster_summary.csv: cluster_id,lsoa_count,rank; outputs/hotspot_map.png.
