# PI-HDQG — Physics-Informed Hierarchical Dual-Quantum Graph Learning for PolSAR Vehicle Recognition

**Sakthi Prabhu Gunasekar · Prasanna Kumar Rangarajan**  
Amrita School of Computing, Amrita Vishwa Vidyapeetham, Chennai, India

[![Paper DOI](https://img.shields.io/badge/IEEE%20Access-DOI-00629B)](https://doi.org/10.1109/ACCESS.2026.3757204) [![Architecture video](https://img.shields.io/badge/YouTube-Architecture-red)](https://youtu.be/6lSjD9Ph0E0) [![Status](https://img.shields.io/badge/reproducibility-archive%20audit-orange)](docs/EXPERIMENT_INDEX.md)

**PRIVATE REPRODUCIBILITY WORKSPACE — NOT A PUBLIC RELEASE.** The current repository contains historical experiment notebooks and numerical evidence checked against the final submission manuscript. This is an archive audit, not a claim that the experiments have been independently rerun. Dataset redistribution terms, source licensing and clean-environment execution remain to be verified.

## Overview

PI-HDQG studies whether physics-aware graph construction and compact quantum relation operators can model local scattering-center interactions and whole-target context in fully polarimetric SAR. Rather than encode raw imagery into quantum circuits, it works with compressed local and global representations. The model uses 23,033 trainable parameters, including 94 quantum parameters.

- **Paper:** [IEEE Access DOI 10.1109/ACCESS.2026.3757204](https://doi.org/10.1109/ACCESS.2026.3757204)
- **Architecture video:** [Watch on YouTube](https://youtu.be/6lSjD9Ph0E0)
- **Dataset record:** [ATR-HAPV, Science Data Bank](https://doi.org/10.57760/sciencedb.j00001.01627)
- **Research guide:** [Architecture, experimental settings and usage](docs/RESEARCH_GUIDE.md)

## Architecture

The following conceptual diagram is based on Sections III–IV and Table 3 of the manuscript; it is not the publisher's original figure.

```mermaid
flowchart TD
    A["PolSAR chip: 96 × 96 physics representation"]
    A --> B["Dominant scattering centers: N = 12"]
    A --> G["Whole-target physics descriptor: 28-D"]
    B --> C["18-D physics features + shared multi-scale CNN"]
    C --> D["Sparse physics-affinity graph: K = 3"]
    D --> E["Local quantum relation operator: 4 qubits, 2 layers"]
    E --> F["Two local message-passing rounds"]
    G --> H["Global quantum context: 6 qubits, 3 re-uploading layers"]
    F --> I["Gated global-to-local relation correction"]
    H --> I
    I --> J["Graph pooling and 10-class classification"]
```

The global encoder supplies context through the graph, not through an independent classifier shortcut. Reference graph affinities combine spatial, polarimetric and relative-phase distances. The 4-qubit relation circuit yields 12 expectation values; the 6-qubit global circuit yields 18. The nominal circuit count is 85 logical evaluations per sample for the reference configuration, not a speedup claim.

| Component | Configuration |
|---|---|
| Input / graph | 96 × 96; 12 scattering centers; up to 3 neighbours |
| Local patch scales | 7, 11, 17, 23 pixels |
| Node / global physics features | 18-D / 28-D |
| Local PQC | 4 qubits; 2 layers; 40 trainable quantum parameters |
| Global PQC | 6 qubits; 3 layers; 54 trainable quantum parameters |
| Whole model | 23,033 trainable parameters |
| Evaluation | 2,120 chips; 10 classes; 25°, 30°, 45° |

## Manuscript-reported results

Accuracy and Macro-F1 are mean ± sample standard deviation in percent, unless stated otherwise. The main ten-run paired series and the independent five-run control series must not be conflated.

| Model / experiment | Runs | Accuracy (%) | Macro-F1 (%) |
|---|---:|---:|---:|
| PI-HDQG Full | 10 | 81.02 ± 2.02 | 80.76 ± 2.44 |
| NoEnt | 10 | 76.61 ± 2.68 | 76.80 ± 2.25 |
| Classical EdgeGATv2 | 5 | 83.14 ± 2.60 | 83.12 ± 2.62 |
| Classical EdgeConv | 5 | 82.05 ± 3.70 | 82.06 ± 3.72 |
| Local4Q + ClassicalGlobal | 5 | 79.00 ± 2.81 | 79.43 ± 2.47 |
| ClassicalEdge + 6QGlobal | 5 | 78.36 ± 3.49 | 78.32 ± 3.48 |
| NoGlobal (separate series) | 5 | 79.73 ± 2.96 | 79.68 ± 3.00 |

The paired Full–NoEnt accuracy difference is +4.41 percentage points (ten matched seeds; exact two-sided Wilcoxon W = 0, p = 0.00195). Classical controls remain competitive; these results do not establish quantum advantage. Unseen-angle accuracy is 25.61–48.97%, identifying a significant limitation.

### Frozen-checkpoint IBM QPU pilot (20 held-out chips)

| Execution | Correct | Accuracy | Macro-F1 |
|---|---:|---:|---:|
| Exact statevector | 16/20 | 80.00% | 77.05% |
| IBM QPU | 15/20 | 75.00% | 72.05% |

The paired predictions agree on 18/20 chips. These are subset-level hardware feasibility results, not full-test-set performance or quantum advantage.

## Original experiment notebooks and archived evidence

The original code and saved numerical outputs have been checked, not retrained. Some notebooks are historical progress snapshots; their complete archived CSV records are linked separately. Open in GitHub or Colab (repository access required), inspect the provenance cell, and adjust paths and data access before executing.

| Study | Original notebook | Archived results | Audit status |
|---|---|---|---|
| LOAO (Table 7) | [Notebook](notebooks/SQG_V3IQ2_LOAO_ALL_ANGLES_5SEEDS_AUTORESUME.ipynb) · [Colab](https://colab.research.google.com/github/SakthiGs/PI-HDQG-PolSAR-Vehicle-Recognition/blob/main/notebooks/SQG_V3IQ2_LOAO_ALL_ANGLES_5SEEDS_AUTORESUME.ipynb) | [15 seed records](results/LOAO/README.md) | All 15 saved runs match |
| Graph sensitivity (Table 10) | [Notebook](notebooks/SQG_V3IQ2_GRAPH_SENSITIVITY_ALL_VARIANTS_GPU_AUTORESUME_COLAB.ipynb) · [Colab](https://colab.research.google.com/github/SakthiGs/PI-HDQG-PolSAR-Vehicle-Recognition/blob/main/notebooks/SQG_V3IQ2_GRAPH_SENSITIVITY_ALL_VARIANTS_GPU_AUTORESUME_COLAB.ipynb) | [40 run records](results/GRAPH_SENSITIVITY/README.md) | 35 saved rows match; 40-row archive covers all seven paper variants + separate baseline |
| Physics descriptor ablations (Table 11) | [Notebook](notebooks/SQG_V3IQ2_PHYSICS_NODE_DESCRIPTOR_ABLATIONS_5SEED_CPU_AUTORESUME.ipynb) · [Colab](https://colab.research.google.com/github/SakthiGs/PI-HDQG-PolSAR-Vehicle-Recognition/blob/main/notebooks/SQG_V3IQ2_PHYSICS_NODE_DESCRIPTOR_ABLATIONS_5SEED_CPU_AUTORESUME.ipynb) | [15 seed records](results/PHYSICS_ABLATIONS/RESULTS_PROGRESS.csv) | 14 visible rows match; full CSV completes three five-seed variants |
| NoGlobal (Table 12) | [Notebook](notebooks/SQG_V3IQ2_CONTROLLED_ABLATIONS_5SEED_CPU_READY.ipynb) · [Colab](https://colab.research.google.com/github/SakthiGs/PI-HDQG-PolSAR-Vehicle-Recognition/blob/main/notebooks/SQG_V3IQ2_CONTROLLED_ABLATIONS_5SEED_CPU_READY.ipynb) | [5 seed records](results/NO_GLOBAL/RESULTS_PROGRESS.csv) | All five saved runs match |
| IBM QPU pilot (Table 18) | [Notebook](notebooks/SQG_V3IQ2_IBM_QPU_20_IMAGE_2_PER_CLASS_RESUMABLE_COLAB.ipynb) · [Colab](https://colab.research.google.com/github/SakthiGs/PI-HDQG-PolSAR-Vehicle-Recognition/blob/main/notebooks/SQG_V3IQ2_IBM_QPU_20_IMAGE_2_PER_CLASS_RESUMABLE_COLAB.ipynb) | [20 paired predictions](results/IBM_QPU_20/paired_predictions.csv) | Completion log and prediction metrics match; live QPU flags disabled; backend records pending |
| Forward-pass latency | [Existing add-on notebook](notebooks/PI_HDQG_R1C1_200_CPU_GPU_Benchmark_FIXED_Addon.ipynb) · [Python add-on](scripts/PI_HDQG_R1C1_200_CPU_GPU_Benchmark_FIXED.py) | [2,000 timing records](results/R1C1_forward_latency_200/README.md) | Median CPU 42.89 ms/chip, T4 GPU 76.89 ms/chip, separate checkpoint |

**Pending:** Primary Full–NoEnt ten-run notebook, complete classical/hybrid control notebooks, finite-shot noise notebook at the final manuscript's shot counts, full backend job records, checkpoints and split reconstruction. The [experiment index](docs/EXPERIMENT_INDEX.md) distinguishes manuscript claims from archived evidence.

## Getting started

1. Read the [paper](https://doi.org/10.1109/ACCESS.2026.3757204), [research guide](docs/RESEARCH_GUIDE.md) and [data access policy](docs/DATA_ACCESS.md).
2. Inspect the CSV evidence and original saved notebook outputs. Training is unnecessary for reviewing recorded results.
3. For experimental execution, obtain the ATR-HAPV dataset under the provider's conditions, configure your own input/output paths and reconstruct the documented class–angle splits. Do not copy the historical author's Drive paths literally.
4. Use the environment and hyperparameters listed in the research guide. Restore checkpoints only from an authorized source, and keep IBM credentials out of notebooks and version control.
5. The QPU notebook is an archived inference workflow; all real-hardware execution switches in the shared copy are disabled. Running hardware requires explicit user authorization, an account and quota.

## Citation

Gunasekar, S. P., and Rangarajan, P. K., “Physics-Informed Hierarchical Dual-Quantum Graph Learning for PolSAR Vehicle Recognition,” *IEEE Access*, 2026. DOI: [10.1109/ACCESS.2026.3757204](https://doi.org/10.1109/ACCESS.2026.3757204).

See [CITATION.cff](CITATION.cff) for machine-readable citation metadata. Cite the paper and identify the repository commit used in any follow-on work.

## Data, licensing and release status

No original PolSAR image chips, MATLAB files or image-derived arrays are added. Obtain data from the original provider; redistribution rights and the code license are not yet finalized. See [data access notes](docs/DATA_ACCESS.md) and the [release checklist](docs/RELEASE_CHECKLIST.md). This private repository should not be cited as a completed public reproducibility package.
