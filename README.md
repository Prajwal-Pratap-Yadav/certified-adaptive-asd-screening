<div align="center">

# Certified Adaptive ASD Screening

**Calibrated adaptive questionnaires with class-conditional risk control, label-provenance audits, and external validation.**

<p>
  <img alt="Version 3.0.0" src="https://img.shields.io/badge/version-3.0.0-2563EB">
  <img alt="Python 3.13" src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white">
  <img alt="Kaggle" src="https://img.shields.io/badge/Reference%20platform-Kaggle-20BEFF?logo=kaggle&logoColor=white">
  <img alt="MIT License" src="https://img.shields.io/badge/License-MIT-2ea44f">
</p>

[**Open the notebook**](certified_adaptive_asd_screening.ipynb) · [Dataset provenance](docs/DATA_SOURCES.md) · [Citation metadata](CITATION.cff)

</div>

> [!IMPORTANT]
> This is a research implementation for evaluating screening questionnaires. **Screening is not diagnosis.** CAQ is certified against the full-length decision of the same questionnaire, not against a clinical diagnosis. A positive screening result should prompt appropriate specialist assessment; this software is not a medical device or a standalone diagnostic system.

## Overview

This repository contains the clean v3.0.0 Jupyter notebook used for the certified adaptive autism screening research workflow. It studies Q-CHAT, AQ-10, and M-CHAT-R data, with a particular focus on whether dataset labels are independent diagnoses or are derived from questionnaire scoring rules, whether apparent model performance is affected by leakage, and whether adaptive administration can retain the full-form decision while asking fewer items.

The proposed **Calibrated Adaptive Questionnaire (CAQ)** administers items one at a time. It uses an exact posterior for the full-form decision, greedy expected-information-gain item ordering, and class-conditional Learn-then-Test (LTT) calibration to control disagreement with the full-form decision. Where calibration data are too small to support a statistical certificate, the method falls back to exact curtailment.

### Release facts

| Property | Value |
|---|---|
| Code version | <code>asd-final-3.0.0</code> |
| Notebook | <code>certified_adaptive_asd_screening.ipynb</code> |
| Notebook format | Jupyter nbformat 4.5 |
| Cells | 58 total: 24 Markdown, 34 code |
| Saved outputs | None; clean source notebook |
| Notebook SHA-256 | <code>0c3e721aa91345483559785a8b8f926b4c50a6736cbb77056c72eecf56373c77</code> |
| Reference run | Kaggle, 4 CPUs, 31 GB RAM, NVIDIA Tesla T4 |
| Reference runtime | 40.9 minutes |
| Reference completion | 34 / 34 code cells; <code>ALL STAGES COMPLETE</code> |
| Reference output archive | 2.34 MB, 226 files |
| Reference result package | 2.34 MB, 226 files |

The notebook was uploaded to this repository without modifying its source. Its Git blob SHA was checked against the uploaded file.

## Research questions

The notebook organizes the work around six questions:

| ID | Question |
|---|---|
| RQ1 · Provenance | Are labels deterministic or near-deterministic functions of questionnaire items, and what can ML add beyond the scoring rule? |
| RQ2 · Item efficiency | Can an adaptive questionnaire reproduce the full-form decision with a certified error bound while asking fewer items than fixed short forms? |
| RQ3 · Reference task | Where an independent reference standard exists, do item-level models improve on total-score rules, and can adaptive administration remain non-inferior while asking fewer items? |
| RQ4 · Trustworthiness | Are probabilities calibrated, do conformal sets achieve nominal coverage, and what is the decision-curve net benefit? |
| RQ5 · Generalisation | How do results change across files, groups, and populations? |
| RQ6 · Measurement | Are item sets reliable and unidimensional, and do items function differently across demographic and country groups? |

## Method at a glance

```mermaid
flowchart TD
    A["Public questionnaire datasets"] --> B["File, label and item provenance audit"]
    B --> C["Cohort roles, duplicate groups and contribution gate"]
    C --> D["Train / calibration / test splits"]
    D --> E["CAQ: posterior + information-gain item order"]
    E --> F["Class-conditional Learn-then-Test"]
    F --> G{"Certificate available?"}
    G -->|Yes| H["Certified adaptive stopping"]
    G -->|No| I["Exact-curtailment fallback"]
    H --> J["Sealed external validation and reporting"]
    I --> J
```

### CAQ and its guarantees

- **Posterior model:** a latent-class item model computes the posterior of the full-form decision after any subset of answers. Rule-labelled cohorts use mixtures of Poisson-binomial distributions over unanswered items; the reference cohort uses a class-conditional latent-class model.
- **Question ordering:** items are selected one at a time by greedy expected information gain.
- **Stopping:** administration stops when posterior log-odds clear a calibrated margin or when the decision is already determined.
- **Risk control:** fixed-sequence LTT is applied on calibration data inside the training fold. Under its stated exchangeability and independence conditions, the certificate controls disagreement with the full-length decision separately among full-form positives and full-form negatives, at the configured level.
- **Insufficient calibration data:** when no statistical certificate can be issued, exact curtailment stops only when remaining items cannot change the decision.
- **Missingness:** unanswered items are marginalised exactly; a separate MNAR-robust rule handles informative refusals.

The guarantee concerns **fidelity to a questionnaire's full-length decision**. It must not be described as a guarantee of diagnostic accuracy.

## What is evaluated

The notebook includes:

- label-provenance audits and a contribution gate to distinguish rule-derived labels from independent reference diagnoses;
- file-level and cross-file duplicate/dependence checks, group-aware splits, leakage audits, and a leakage canary;
- repeated nested cross-validation for the primary diagnosed cohort;
- an exploratory second diagnosed cohort with a weak reference standard;
- adaptive versus fixed short-form comparisons, certificate audits, and question-order equivalence tests;
- a graded-response CAT stand-in, label-noise simulations, and explanation-stability analyses;
- cross-population transfer (including leave-one-dataset-out / leave-one-group-out analyses), psychometrics, and differential item functioning;
- sealed external-cohort release, benchmark replication, and one-time external evaluation;
- STARD 2015 and TRIPOD+AI reporting tables, evidence pointers, a decision ledger, and a reviewer attack list.

### Baselines and ablations

Baselines include the instrument's total-score rule; logistic regression; decision trees; random forests; extra trees; SVM; k-NN; XGBoost; LightGBM; CatBoost; MLP; and FT-Transformer when a GPU is available. Interpretable comparators include a monotone gradient-boosting model, a sparse integer score, and an EBM when its optional package is installed.

CAQ ablations compare adaptive, training-selected fixed, and natural item order; calibrated stopping, zero-error curtailment, and an uncalibrated margin; and BIC-selected latent classes versus a single-class model.

## Reference-run findings

The following results are from the **18 December 2026 Kaggle reference run**. The paper's values come from <code>paper_assets_full_37053b4a.zip</code>. Do not mix them with the superseded <code>ASD_paper_package_5d22d77d9e.zip</code> package from 13 December 2026.

| Analysis | Reference result |
|---|---|
| Primary PE endpoint | PASS; 8.34 vs 21.72 items, Δ +13.38 [ +8.92, +17.84 ] |
| Other confirmed endpoints | S1a, S1c, S3, S5, S6, and S7-MG: PASS |
| S11 adaptive vs fixed | +0.47 items [ −2.55, +3.48 ]; the primary method is certified stopping in any order |
| Sollis replication on DB4 | Four items; AUROC 0.867 [0.821, 0.909], sensitivity 0.84, specificity 0.80 at threshold 0.3 |
| Published Q-CHAT-10 ≥ 3, Polish cohort | Sensitivity 0.911 [0.850, 0.953]; specificity 0.821 [0.739, 0.885] |
| Saudi dataset audit | 88.5% of rows were in ordered runs identical to DB4; 506 rows minus 25 duplicates = 481, matching DB4's size. It is excluded as dependent, not treated as independent cross-country validation. |
| Egyptian cohort | 130 ASD and 70 non-ASD (n = 200); the <code>Class</code> field is a weak reference, not ground truth. |
| Certificate power | 18 of 52 certificates were underpowered and fell back to exact curtailment. |

For the primary PE comparison, interpret the reported item difference in the endpoint's prespecified direction; do not reverse the sign or describe it as a diagnostic-accuracy gain. The S11 interval includes zero and does not demonstrate a reduction on its own.

### Reproducibility comparison

A second-platform run used 2 CPUs without a GPU and completed in 28.7 minutes. Across 84 result tables, the Kaggle and second-platform runs had 62 byte-identical tables and 10 differences attributable only to floating-point noise below 1e-9. The remaining 12 differences were associated with the GPU-only FT-Transformer row (five tables), the graded-response comparator (at most 0.04 items), the shortcut audit and leakage canary (AUROC differences below 3e-4), and tables quoting these values or listing the input files. The manuscript's values are those from the Kaggle reference run.

The GPU affects only the FT-Transformer baseline. Without a GPU, that model is skipped and five model-comparison tables have one fewer row; the notebook states that the other analyses are unchanged.

## Datasets

Attach these four Kaggle datasets as notebook inputs:

| Kaggle dataset | Contents and role |
|---|---|
| [Autism Dataset](https://www.kaggle.com/datasets/prajwalpratapyadav/autism-dataset) | Six Q-CHAT-10 / AQ-10 screening files; labels follow questionnaire scoring rules and are primarily useful for provenance, item-efficiency, calibration, and shift analyses. |
| [Additional Dataset](https://www.kaggle.com/datasets/prajwalpratapyadav/additional-dataset) | OSF 4pd2m adult AQ-10 sample and Polish Q-CHAT-25 with community diagnoses. |
| [Saudi toddler ASD screening data](https://www.kaggle.com/datasets/asdpredictioninsaudi/asd-screening-data-for-toddlers-in-saudi-arabia) | Saudi Q-CHAT-10, 506 records; the Kaggle licence was shown as <em>Unknown</em> in the reference review. |
| [Egyptian ASD symptomatic dataset](https://www.kaggle.com/datasets/prajwalpratapyadav/egyptian-asd-symptomatic-dataset) | 13 M-CHAT-R items and the initial clinical diagnosis for 200 children; weak-reference exploratory cohort. |

Data are **not stored or redistributed** in this repository. The notebook searches the input root recursively, hashes discovered files, records sheet inventories, and reports missing datasets by their exact Kaggle identifier while continuing with the remaining inputs. See [DATA_SOURCES.md](docs/DATA_SOURCES.md) before reuse.

## Reproduce the notebook

### Kaggle

1. Open <code>certified_adaptive_asd_screening.ipynb</code> in Kaggle using **File → Import notebook**.
2. Attach all four datasets through **Add Data**.
3. Optionally enable a **GPU T4**. It is used only by the FT-Transformer baseline.
4. Select **Run All**.
5. Inspect the final cell-status table and confirm <code>ALL STAGES COMPLETE</code>.
6. Download the generated <code>paper_assets_full_&lt;input hash&gt;.zip</code> from the Output panel.

### Local execution

Install the base dependencies:

```bash
python -m pip install numpy pandas scipy scikit-learn matplotlib openpyxl jupyter nbconvert
```

Optional packages are used only when installed: <code>pyreadstat</code>, <code>xgboost</code>, <code>lightgbm</code>, <code>catboost</code>, <code>shap</code>, <code>torch</code> (GPU-only FT-Transformer), <code>psutil</code>, and <code>interpret</code> (EBM). A single guarded <code>pyreadstat</code> installation attempt may be made for SPSS files; otherwise the notebook uses its verified fallback reader or reports the file as skipped.

Set the input and output roots, then execute:

```bash
export ASD_INPUT_ROOT=/path/to/data
export ASD_WORK_ROOT=/path/to/output
export ASD_PROFILE=full   # or smoke for a fast code-path check; outputs are marked SMOKE-TEST

jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=-1 \
  certified_adaptive_asd_screening.ipynb --output executed.ipynb
```

The input root may contain any nested folder layout. The default Kaggle roots are <code>/kaggle/input</code> and <code>/kaggle/working</code>. The full profile is the default.

### Reference software environment

| Package | Reference version |
|---|---:|
| Python | 3.13.16 |
| NumPy | 2.1.3 |
| pandas | 2.3.3 |
| SciPy | 1.16.3 |
| scikit-learn | 1.6.1 |
| matplotlib | 3.10.0 |
| openpyxl | 3.1.5 |
| XGBoost | 3.4.1 |
| LightGBM | 4.6.0 |
| CatBoost | 1.2.10 |
| SHAP | 0.54.1 |
| PyTorch | 2.11.0+cu130 |
| pyreadstat | 1.3.8 |

The notebook also compiles under Python 3.11 and 3.12. Exact outputs may vary with package versions and hardware; the notebook records the actual environment for each run.

## Output package

The final cell writes <code>paper_assets/</code> and creates <code>paper_assets_&lt;profile&gt;_&lt;input hash&gt;.zip</code>, splitting it into complete numbered ZIP parts of at most 20 MB when necessary. The package includes:

- CSV and LaTeX tables; vector PDF and 300-dpi PNG figures;
- <code>results.json</code>, <code>config.json</code>, <code>versions.json</code>, <code>run_manifest.json</code>, and <code>asset_index.json</code>;
- <code>run_log.txt</code>, <code>cell_status.csv</code>, and <code>section_status.csv</code>;
- the frozen, hashed <code>analysis_plan.json</code>;
- provenance, column-mapping, label-definition, and participant-flow tables;
- leakage audit, decision ledger, reviewer attack list, paper summary, and claims ledger;
- STARD 2015 and TRIPOD+AI reporting tables and benchmark comparisons;
- <code>references.bib</code> and <code>ZIP_MANIFEST.csv</code> with file sizes and SHA-256 hashes.

The package is built and checked before it replaces an older output. Raw rows are not written to <code>paper_assets/</code>.

## Determinism and execution controls

- Global seed: <code>20261216</code>.
- Cross-validation seeds: <code>11, 22, 33, 44, 55</code>, with five folds each.
- Numerics are single-threaded; parallel work is restricted to independent seeded folds.
- The analysis plan is frozen and hashed before data are read. Reference plan hash prefix: <code>49478d6b2e13</code>.
- Checkpoints under <code>paper_assets/cache</code> are reused on reruns.
- Each code cell has a success, failure, skipped-dependency, or incomplete banner. The last cell runs even after earlier failures and reports whether all stages completed.

## Data ethics and limitations

- No attempt is made to identify or link individuals. Identifier columns are used only for duplicate detection.
- Outputs are aggregate tables and figures. Subgroups smaller than 30 people are not analysed for fairness or DIF.
- The primary adaptive certificate concerns agreement with the full-form decision, not clinical diagnosis.
- The Polish diagnosed cohort is a case-control sample; its sampled prevalence is not population prevalence. PPV, NPV, and decision-curve quantities are conditional on that sample or explicitly stated screening prevalences.
- The Egyptian cohort is exploratory and has a weak reference standard; its <code>Class</code> field must not be treated as ground truth.
- The Saudi dataset is dependent on DB4 in the reference audit and is not independent cross-country validation.
- Prospective validation remains necessary before claims about real-world clinical utility.

## References

- Thabtah (2019), *Health Information Management Journal*. DOI: [10.1177/1460458218796636](https://doi.org/10.1177/1460458218796636). The associated expression of concern must also be acknowledged: [10.1177/1460458220948624](https://doi.org/10.1177/1460458220948624).
- Gollwitzer et al. (2019), *PNAS*. DOI: [10.1073/pnas.1911460116](https://doi.org/10.1073/pnas.1911460116).
- Polish Q-CHAT-25 data, Mendeley Data: [10.17632/tmpkt2mfkg.2](https://doi.org/10.17632/tmpkt2mfkg.2).
- Tseng et al. (2026), *JAMA Network Open*. DOI: [10.1001/jamanetworkopen.2026.22227](https://doi.org/10.1001/jamanetworkopen.2026.22227).
- Ardulov et al. (2021), *Scientific Reports*, 11:11730.
- Sollis et al. (2025), *Scientific Reports*, 15:39091.
- Samejima (1969); Wald (1945); Schuirmann (1987); Kendall and Babington Smith (1939).
- STARD 2015: [10.1136/bmj.h5527](https://doi.org/10.1136/bmj.h5527).
- TRIPOD+AI: [10.1136/bmj-2023-078378](https://doi.org/10.1136/bmj-2023-078378).
- Egyptian dataset record: [10.57760/sciencedb.20788](https://doi.org/10.57760/sciencedb.20788).

See the notebook-generated <code>references.bib</code> for the full reference list and DOI-resolved metadata.

## Citation

A provisional <code>CITATION.cff</code> is included for repository metadata. Add the finalized paper title, complete author list, venue, and manuscript DOI once publication details are fixed. Please cite the associated manuscript when available.

## License

The repository includes an **MIT License** for the software, with a 2026 copyright notice for Prajwal Pratap Yadav. The MIT License applies to the repository code and accompanying software documentation; it does **not** grant rights to redistribute the external datasets. Dataset access, attribution, and reuse remain subject to each dataset's own terms. Check [LICENSE](LICENSE) before reuse.
