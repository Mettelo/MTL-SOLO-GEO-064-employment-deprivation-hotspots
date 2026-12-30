# Acceptance criteria — MTL-SOLO-GEO-064

Use NOT RUN, PASS, FAIL or BLOCKED. Do not conflate assignment acceptance with a proposed performance target. Critical defects block acceptance.

| Gate | Pass evidence |
|---|---|
| AC1 / D1 | Scope frozen, original source/version/date/hash, rights and attribution, data profile/field mapping, actual exclusions and assumptions recorded. |
| AC2 / D2 | R2–R3 implementation runs locally or refreshes in editable tools; output contract fulfilled; errors visible. |
| AC3 / D3 | All K1–K4 computed correctly or explicitly blocked with evidence; denominators, units, source reconciliation and decision evidence. |
| AC4 / D4 | All T1–T5 executed and recorded; critical integrity issues fixed/retested. |
| AC5 / D5 | Sponsor question answered using at least three measured findings, two next actions and one material limitation; no unsupported outcome claims. |
| AC6 / D6 | Evidence index, actual commands/GUI steps, final tag and reviewer access, assistance disclosure and contributions complete. |

## Required domain tests
| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Key/decile integrity | Check uniqueness, 1–10 and missing labels. | No duplicate; invalid/missing not silently mapped. |
| T2 — Spatial join | Audit five source codes/deciles and geometry validity. | Exact agreement or logged blocker. |
| T3 — Adjacency logic | Synthetic simple polygons sharing edge, corner only, or separated; check five actual neighbour pairs. | Only edge-sharing connects; same cluster transitive. |
| T4 — Component conservation | Sum component sizes and check each flagged code. | Each appears once; totals equal. |
| T5 — Rerun | Repeat from frozen data and adjacency rule. | Same assignments and rankings. |

Record all in [test-results template](../docs/03-validation/test_results.csv). Label self-testing; no imaginary reviewer. If source unavailable, mark blocked with evidence. Use [rubric](ASSESSMENT_RUBRIC.md) for threshold score.
