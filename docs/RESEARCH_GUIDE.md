# Research guide — PI-HDQG

This guide summarizes the final submission manuscript (Sections III–V and Tables 1–4) and the historical notebook archive. DOI: [10.1109/ACCESS.2026.3757204](https://doi.org/10.1109/ACCESS.2026.3757204). No retraining or fresh QPU execution was performed for the repository audit dated 2026-12-05.

## 1. Dataset and protocol

The study uses Scenario 1 of ATR-HAPV, 2,120 fully polarimetric SAR target chips covering ten vehicle classes and acquisition angles 25°, 30°, and 45°. Original dataset: [Science Data Bank](https://doi.org/10.57760/sciencedb.j00001.01627); dataset paper: [Wang et al.](https://doi.org/10.11922/11-6035.csd.2025.0094.zh). Obtain data directly under the provider's conditions; the original imagery is not included.

The mixed-angle split is jointly stratified by class and angle (approximately 60/20/20). The recorded split contains 1,260 training, 420 validation and 440 test chips. For 25° and 30°, each angle contributes 420/140/150; for 45°, 420/140/140. The primary Full–NoEnt series uses seeds 0–9; separate reviewer-control, graph, physics and leave-one-angle-out (LOAO) series use five seeds, 0–4. A seed controls both split and initialization. Fit normalization and select checkpoints on training/validation, never on test. Only use paired tests when corresponding split identities match.

LOAO trains and validates on two acquisition angles and tests exclusively on the held-out third. Do not mix its results with the mixed-angle experiment.

## 2. Model components

| Component | Manuscript configuration |
|---|---|
| Input | 96 × 96 physics representation |
| Nodes | 12 dominant scattering centers |
| Sparse graph | Up to 3 neighbours per node |
| Shared patch CNN | 7, 11, 17, 23-pixel neighborhoods |
| Local physics descriptor | 18 features |
| Whole-target physics descriptor | 28 features |
| Local quantum relation operator | 4 qubits, 2 layers, 40 trainable parameters, 12 expectation readouts |
| Global quantum context | 6 qubits, 3 re-uploading layers, 54 trainable parameters, 18 expectation readouts |
| Message passing | Two local rounds and gated global-to-local context correction |
| Classifier | Graph pooling and ten-class readout; no independent global shortcut |
| Total trainable parameters | 23,033, of which 94 are quantum parameters |

**Node descriptors:** log-transformed span, trace-normalized diagonal polarimetric terms, magnitude of off-diagonal coupling, sine/cosine phase representations, scattering-mechanism summaries (entropy, anisotropy, normalized alpha), and target-relative geometry. Learned multiscale patch features complement these fixed descriptors.

**Edge affinity:** w_ij = exp(−α d_xy − β d_pol − γ d_phase). Reference coefficients (α, β, γ) = (1.6, 1.0, 0.8), fixed architectural hyperparameters rather than universal constants.

**Local circuit:** two 2-qubit registers encode source and neighbour embeddings; trainable rotations and physics-conditioned cross-register RZZ interactions generate ZZ, XX and YY expectations (12 outputs). A classical decoder converts these to messages. The global encoder summarizes whole-target physics through a six-qubit circuit. Local context is refined using gated global-to-local relations before graph pooling. At N=12, K=3 the reference nominal workload is 72 local-relation evaluations + 12 relation correction evaluations + 1 global evaluation = 85 logical circuit evaluations per sample. Actual workloads may depend on the graph; this is not physical runtime or speedup.

## 3. Training configuration

| Setting | Value |
|---|---|
| Optimizer | Adam |
| Initial learning rate | 0.001 |
| Weight decay | 0.0003 |
| Batch size | 8 |
| Gradient clipping | 1.0 |
| Label smoothing | 0.05 |
| Maximum epochs | 60 |
| Early stopping patience | 15 epochs |
| Scheduler | Cosine annealing, Tmax=60 |
| Primary simulation | PyTorch exact differentiable statevector |
| Metrics | Test accuracy and macro-averaged F1 |

The manuscript records the original main notebook environment as PyTorch 2.11.0+cu128, NumPy 2.1.3, pandas 2.2.3 and Tesla T4 GPU. Subsequent five-seed controls recorded PyTorch 2.11.0+cu130; real-hardware inference recorded Qiskit 2.6.0, Qiskit IBM Runtime 0.50.0 and PyTorch 2.11.0+cpu. These are historical workflow-specific version records, not a single guaranteed environment lock. Check the setup cells in the notebook you use.

## 4. How to use the archive

1. Inspect the root README and [experiment index](EXPERIMENT_INDEX.md), choose the matching notebook, and read its first provenance cell. Use GitHub or Colab with repository access.
2. To review reported metrics without training, inspect the CSV files. Accuracy and Macro-F1 columns in seed-level CSVs are fractions, converted to percentages by multiplying by 100. Compute means and **sample** standard deviations (ddof=1) over unique seeds within the same series. Keep held-out angles and variant labels separate.
3. For experimental execution, obtain the dataset under the provider's terms. Edit the input/output directory settings in the notebook; historical Drive paths are not portable. The archive is not a standalone training package. The original source data, complete split definitions, checkpoints and fully pinned dependencies must be obtained or reconstructed before a clean rerun.
4. Save run configuration, seed, split hash, model hash and actual metrics for each run. Keep historical outputs unchanged and use a separate results directory for any new experiment.
5. The IBM notebook is for historical analysis; connection and real-hardware flags were reset to False. Do not submit jobs until explicitly enabling the workflow with your own credentials and quota. Never commit keys, instance CRNs or access tokens.

## 5. Result interpretation and limits

- Table 7: strict unseen-angle accuracy 25.61 ± 2.36% (25°), 42.76 ± 3.54% (30°), 48.97 ± 2.20% (45°).
- Table 10: seven five-seed graph variants match the archived 40-row evidence. The eighth archived series is a distinct graph-sensitivity baseline; never substitute it for the original five-run Full reference.
- Table 11: No node phase 79.14 ± 2.17%; no node polarimetric channels 77.55 ± 3.40%; geometry-only nodes 73.59 ± 2.30%. These controls remove selected node channels, not necessarily every physics representation pathway.
- Table 12: NoGlobal 79.73 ± 2.96% accuracy and 79.68 ± 3.00% Macro-F1. The separate Full–NoEnt and classical-control series are not paired against NoGlobal.
- Table 18: the same 20 chips yield 16 correct statevector and 15 correct hardware predictions; 18/20 predictions agree. The archived CSV reproduces 77.05% and 72.05% Macro-F1, respectively. The 1,696 logical circuit evaluations and 80 sequential stages are not 1,696 physical jobs. Full backend job records still require audit.
- Forward latency: separate frozen checkpoint, 200 samples × 5 passes per device, batch size one. CPU 42.89 ms/chip median; Tesla T4 GPU 76.89 ms/chip. Excludes preprocessing, transfers and QPU execution.

The reported experiments establish a compact physics-informed architecture and preliminary feasibility. Classical models remain competitive, the model generalizes poorly to unseen angles, and no quantum performance advantage or speedup has been established.

## 6. Reuse and citation

Cite the paper, the dataset record, and the repository commit used. Contact the authors regarding the missing artifacts and code reuse permissions until a formal license and complete public release are available. See [data access](DATA_ACCESS.md), [experiment inventory](EXPERIMENT_INDEX.md) and [release checklist](RELEASE_CHECKLIST.md).
