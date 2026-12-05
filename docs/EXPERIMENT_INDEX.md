# Manuscript evidence inventory

Audit updated 2026-12-05 against final submission manuscript Access-2026-54498, DOI [10.1109/ACCESS.2026.3757204](https://doi.org/10.1109/ACCESS.2026.3757204). **No training or fresh QPU execution was performed.** Numeric evidence validation, historical notebook snapshots and clean-environment execution are distinct.

| Evidence block | Manuscript values | Current archive audit |
|---|---|---|
| R1.1 Full forward latency (separate checkpoint) | CPU median 42.89 ms/chip, 200 chips × 5 passes | Raw timings, summary and add-on notebook already uploaded; independent arithmetic verified |
| LOAO / Table 7 | 25.61 ± 2.36%, 42.76 ± 3.54%, 48.97 ± 2.20% | [Original notebook](../notebooks/SQG_V3IQ2_LOAO_ALL_ANGLES_5SEEDS_AUTORESUME.ipynb), [15 runs](../results/LOAO/README.md); saved outputs and archived means/SD match |
| Graph / affinity / Table 10 | Seven five-seed variants, 76.82–78.86% | [GPU sweep notebook](../notebooks/SQG_V3IQ2_GRAPH_SENSITIVITY_ALL_VARIANTS_GPU_AUTORESUME_COLAB.ipynb): all 35 visible rows match archived records. [40-run archive](../results/GRAPH_SENSITIVITY/README.md) includes K=5 and separate baseline. Embedded scientific notebook hash checked. |
| Primary Full vs NoEnt / Tables 8–9 | 10 paired runs; Full 81.02 ± 2.02%, NoEnt 76.61 ± 2.68% | Manuscript-reported only in this repository; matching original complete training notebook and raw paired output remain pending |
| Classical/hybrid controls / Table 12 | EdgeGATv2 83.14 ± 2.60%, EdgeConv 82.05 ± 3.70% | Manuscript-reported; matching original notebooks and complete archived records pending |
| NoGlobal / Table 12 | 79.73 ± 2.96%, Macro-F1 79.68 ± 3.00% | [Original notebook](../notebooks/SQG_V3IQ2_CONTROLLED_ABLATIONS_5SEED_CPU_READY.ipynb), [five-run archive](../results/NO_GLOBAL/RESULTS_PROGRESS.csv); saved values and recalculated means/SD match |
| Physics descriptor ablations / Table 11 | No phase 79.14 ± 2.17%, no polarimetric channels 77.55 ± 3.40%, geometry-only 73.59 ± 2.30% | [Original notebook](../notebooks/SQG_V3IQ2_PHYSICS_NODE_DESCRIPTOR_ABLATIONS_5SEED_CPU_AUTORESUME.ipynb): 14 visible rows match archive; [15-run archive](../results/PHYSICS_ABLATIONS/RESULTS_PROGRESS.csv) reproduces all three complete variant statistics |
| Finite-shot/noise / Table 13 | Analytic and 1,024/4,096 shots per observable | Matching final notebook pending; inspected candidate with 128/512/2,048 shot settings excluded |
| IBM physical-QPU / Tables 16–18 | 15/20 correct hardware vs 16/20 statevector; 18/20 agreement | [Original QPU notebook](../notebooks/SQG_V3IQ2_IBM_QPU_20_IMAGE_2_PER_CLASS_RESUMABLE_COLAB.ipynb), [paired predictions](../results/IBM_QPU_20/paired_predictions.csv); verified accuracy, F1, agreement, logits MAE and logical circuit totals. Backend job-level reconciliation pending. Live flags disabled and identifiers removed from shared outputs. |

## Audit rules and exclusions

- Partial progress notebooks are identified as such; they do not imply the complete final run sequence appears in the saved cell output.
- Candidate primary notebooks with different or incomplete metrics were not uploaded as the manuscript's final ten-run experiment.
- No original image files or image-derived arrays added. Source data access rights, code licensing, environment portability, checkpoint provenance and full split reconstruction remain open.
- No raw tokens or QPU account credentials should be committed. Historical paths need adapting to the researcher's environment.
- See [research guide](RESEARCH_GUIDE.md), [dataset notes](DATA_ACCESS.md), and [release checklist](RELEASE_CHECKLIST.md).
