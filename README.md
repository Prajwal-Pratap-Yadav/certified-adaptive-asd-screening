<div align="center">

# Certified Adaptive ASD Screening

**A reproducible research implementation for evaluating certified adaptive stopping in autism screening.**

<p>
  <img alt="Python 3.13.16" src="https://img.shields.io/badge/Python-3.13.16-3776AB?logo=python&logoColor=white">
  <img alt="Jupyter Notebook" src="https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white">
  <img alt="Kaggle reference run" src="https://img.shields.io/badge/Reference%20run-Kaggle-20BEFF?logo=kaggle&logoColor=white">
  <img alt="Research software" src="https://img.shields.io/badge/Use-Research%20only-6B7280">
  <img alt="Version 3.0.0" src="https://img.shields.io/badge/Version-3.0.0-2563EB">
</p>

</div>

> [!IMPORTANT]
> This repository documents a research implementation and its reference-run findings. It is **not a medical device or diagnostic system**. Results do not replace clinical assessment and do not establish prospective clinical validity.

## Overview

This project evaluates an adaptive autism spectrum disorder (ASD) screening approach using certified stopping, exact-curtailment fallbacks, fixed-length comparisons, reference-method replication, and dataset-integrity audits.

The v3.0.0 reference workflow was executed on Kaggle. It includes cell-level execution reporting, checkpoint reuse, run logs, input-file hashes, and integrity-checked result packaging. Missing input datasets are reported by the notebook; available inputs can still be processed, so runs with different input sets must not be treated as directly comparable.

### At a glance

| Item | Reference configuration |
|---|---:|
| Code version | <code>asd-final-3.0.0</code> |
| Notebook release | 58 cells, including 34 code cells |
| Reference runtime | Approximately 40.9 minutes |
| Execution environment | Kaggle, 4 CPUs, NVIDIA Tesla T4 |
| Python | 3.13.16 |
| Reference code cells completed | 34 / 34 |
| Final stage status | <code>ALL STAGES COMPLETE</code> |

## Research workflow

```mermaid
flowchart LR
    A["Kaggle datasets"] --> B["Input discovery and integrity checks"]
    B --> C["Adaptive and fixed-length analyses"]
    C --> D["Reference comparisons and audits"]
    D --> E["Certificates and exact-curtailment fallbacks"]
    E --> F["Checked research assets and run records"]
```

## Reference findings

The values below are from the **18 December 2026 Kaggle reference run** and the associated <code>paper_assets_full_37053b4a.zip</code> package. Do not mix them with the superseded <code>ASD_paper_package_5d22d77d9e.zip</code> package from 13 December 2026.

| Analysis | Reference finding |
|---|---|
| Primary PE comparison | 8.34 vs 21.72 items; reported difference +13.38 [ +8.92, +17.84 ] |
| S11 adaptive vs fixed | +0.47 items [ −2.55, +3.48 ]; primary method is characterized as certified stopping in any order |
| Sollis replication on DB4 | Four items; AUROC 0.867 [0.821, 0.909], sensitivity 0.84, specificity 0.80 at threshold 0.3 |
| Published Q-CHAT-10 threshold (≥ 3), Polish cohort | Sensitivity 0.911 [0.850, 0.953]; specificity 0.821 [0.739, 0.885] |
| Saudi dataset audit | Not treated as independent cross-country validation because of substantial ordered-run overlap with DB4 |
| Egyptian dataset | Weak reference standard; its <code>Class</code> column is not treated as ground truth |

The notebook reported PASS for PE, S1a, S1c, S3, S5, S6, and S7-MG. See the generated paper-assets package and run records for the complete tables and analysis definitions.

### Interpretation guardrails

- The Saudi input is dependent on DB4 for the purposes of this study; it does not provide an independent cross-country validation set.
- The Egyptian <code>Class</code> label is a weak reference, not an authoritative diagnostic reference standard.
- Eighteen of 52 certificate analyses were underpowered and fell back to exact curtailment.
- The adaptive-versus-fixed S11 interval includes zero; do not claim a demonstrated reduction from that comparison.
- Prospective validation remains open.

## Datasets

The notebook expects these Kaggle datasets to be attached as inputs:

| Dataset | Kaggle identifier | Reference-run handling |
|---|---|---|
| Autism Dataset | <code>prajwalpratapyadav/autism-dataset</code> | Included as an input source |
| Additional Dataset | <code>prajwalpratapyadav/additional-dataset</code> | Included as an input source |
| ASD Screening Data for Toddlers in Saudi Arabia | <code>asdpredictioninsaudi/asd-screening-data-for-toddlers-in-saudi-arabia</code> | Audited as dependent on DB4; not independent validation |
| Egyptian ASD Symptomatic Dataset | <code>prajwalpratapyadav/egyptian-asd-symptomatic-dataset</code> | Used as a weak-reference analysis |

**Dataset access and licensing are separate from this repository's source-code rights.** The Saudi licence was unresolved in the reference review. The Egyptian author and licence details also require verification. Do not redistribute raw datasets or derived assets until the applicable terms have been checked. See [Dataset provenance and licensing](docs/DATA_SOURCES.md).

## Reproducing the reference run

### Kaggle

1. Create a Kaggle notebook using the released v3 notebook.
2. Attach all four dataset inputs listed above.
3. Use the environment and dependency versions recorded in the notebook's README header.
4. Run all cells without modifying the code.
5. Inspect the final stage-status table and confirm <code>ALL STAGES COMPLETE</code>.
6. Review <code>run_log.txt</code>, <code>cell_status.csv</code>, the generated package, and the input SHA-256 records.

> [!WARNING]
> The canonical clean notebook, <code>certified_adaptive_asd_screening.ipynb</code>, was **not present in the repository branch when this README was polished**. Add the released 58-cell notebook before presenting this repository as directly runnable. The repository documentation does not substitute for the executable notebook.

### Reference environment

| Component | Value |
|---|---|
| Platform | Kaggle |
| CPU | 4 CPUs |
| GPU | NVIDIA Tesla T4 |
| Python | 3.13.16 |
| Runtime | Approximately 40.9 minutes |
| Code-cell completion | 34 / 34 |

The Kaggle notebook's 34 code cells were byte-identical to the delivered v3 implementation. Its 58-cell GitHub release counterpart had outputs cleared; a smoke run completed all 34 code cells.

### Reproducibility comparison

The Kaggle and local runs were compared across 84 result tables:

- 62 tables were identical.
- 10 differed only by floating-point noise below 1e-9.
- The remaining 12 differences were associated with the GPU-only FT-Transformer result, the graded-response comparator, the shortcut audit, the leakage canary, and tables quoting those values.

The graded-response comparator differed by at most 0.04 items in the reported comparison. The shortcut-audit and leakage-canary differences were below 3e-4. These differences should be considered when regenerating or comparing results.

## Engineering and auditability

The v3 workflow includes:

- **Cell-level banners:** green after successful execution, red with error details after failure, and explicit skipped or incomplete states when dependencies or data are unavailable.
- **Final stage table:** reports cell status and whether all stages completed.
- **Run records:** <code>run_log.txt</code> and <code>cell_status.csv</code>.
- **Checkpoint reuse:** cached artifacts under <code>paper_assets/cache</code>, including supported prior-output reuse.
- **Integrity-checked packaging:** the new ZIP is built and checked before replacing the prior package; oversized outputs are split into parts of at most 20 MB.
- **Input provenance:** SHA-256 hashes for reference-run input files.
- **Plugin-loader testing:** diagnosed Q-CHAT-25, Q-CHAT-10, or AQ-10 files can be loaded using published keys; this loader was tested only on a simulation cohort.

## Limitations and open work

1. **Prospective validation:** required before making claims about real-world clinical utility.
2. **Licensing:** verify the Saudi dataset description and Egyptian ScienceDB author/licence record before redistribution.
3. **Reference standards:** the Egyptian <code>Class</code> field is weak, and the Saudi dataset is not an independent cohort.
4. **Underpowered certificates:** some analyses fall back to exact curtailment.
5. **Ranking AUROC:** retained as an accepted limitation in the attack audit.
6. **Literature qualification:** acknowledge the expression of concern associated with Thabtah (2019) when citing that work.

## Key references

- Tseng et al. (2026). *JAMA Network Open*. [https://doi.org/10.1001/jamanetworkopen.2026.22227](https://doi.org/10.1001/jamanetworkopen.2026.22227)
- Ardulov et al. (2021). *Scientific Reports*, 11:11730.
- Sollis et al. (2025). *Scientific Reports*, 15:39091.
- Samejima (1969).
- Wald (1945).
- Schuirmann (1987).
- Kendall and Babington Smith (1939).
- STARD 2015.
- TRIPOD+AI.
- Egyptian dataset record: [https://doi.org/10.57760/sciencedb.20788](https://doi.org/10.57760/sciencedb.20788).

Full bibliographic metadata and the final manuscript citation should be added when the manuscript is finalized. The references above are not a substitute for the complete bibliography.

## Citation

A machine-readable citation file is provided in [CITATION.cff](CITATION.cff). Please cite the associated manuscript once it is publicly available.

## License

No repository-level software licence was present when this README was updated. **Public visibility does not itself grant permission to reuse, modify, or redistribute the source code.** Add a licence only after confirming ownership, contributor permissions, and any institutional requirements.

---

<div align="center">

**Certified Adaptive ASD Screening · v3.0.0 · Research use only**

</div>
