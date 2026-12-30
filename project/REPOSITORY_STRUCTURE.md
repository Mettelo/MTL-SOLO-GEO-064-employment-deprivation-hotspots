# Delivery repository structure

```
README.md
CONTRIBUTIONS.md
project/                 # specification and rubric
config/                  # scope and settings/splits
analysis/                # notebooks, QGIS/BI projects, SQL or scripts
src/                     # reusable code if applicable
data/raw/                # original data kept locally (ignored)
data/processed/          # generated data kept locally (ignored)
data/metadata/            # source manifest and dictionaries
docs/01-discovery/       # requirements, profile, scope
docs/02-implementation/  # methods and decisions
docs/03-validation/      # tests and evidence
docs/04-handover/        # recommendation and runbook
outputs/                 # required shareable outputs
evaluation/              # model evidence where applicable
tests/                   # executable or manual checks
submission/              # completed evidence index
```

- **D1 — Discovery and governance:** scope, source manifest and adjacency definition
- **D2 — Implementation:** analysis/hotspots.qgz + reproducible workflow or analysis/hotspots.py
- **D3 — Measured results:** outputs/employment_clusters.gpkg, cluster_summary.csv, hotspot_map.png
- **D4 — Validation:** test results and five spatial spot checks
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

outputs/employment_clusters.gpkg: lsoa_code,employment_decile,priority_flag,cluster_id; outputs/cluster_summary.csv: cluster_id,lsoa_count,rank; outputs/hotspot_map.png.

Use clear relative paths and preserve data licensing. Add files as you implement; placeholders are not completed work.


The master also contains `project/PRACTICAL_WALKTHROUGH.md`, the recommended implementation pathway.
