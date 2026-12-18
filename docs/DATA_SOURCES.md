# Dataset provenance and licensing

This project uses externally hosted research datasets. Dataset access, attribution, permitted use, and redistribution rights are controlled by each source's own terms; they are not granted by this repository.

**Do not commit or redistribute raw datasets, dataset archives, or derived assets unless the relevant permissions have been verified.**

## Input sources

| Dataset | Kaggle identifier | Reference-review status |
|---|---|---|
| Autism Dataset | <code>prajwalpratapyadav/autism-dataset</code> | Input source; verify current licence and attribution terms at the source. |
| Additional Dataset | <code>prajwalpratapyadav/additional-dataset</code> | Input source; verify current licence and attribution terms at the source. |
| ASD Screening Data for Toddlers in Saudi Arabia | <code>asdpredictioninsaudi/asd-screening-data-for-toddlers-in-saudi-arabia</code> | Licence unresolved in the reference review. Read the dataset's **Data Set Description.pdf** on Kaggle before reuse. |
| Egyptian ASD Symptomatic Dataset | <code>prajwalpratapyadav/egyptian-asd-symptomatic-dataset</code> | ScienceDB record resolves at [10.57760/sciencedb.20788](https://doi.org/10.57760/sciencedb.20788), but author and licence details require verification on the record. |

## Dataset-specific research qualifications

### Saudi dataset

The reference audit found substantial ordered-run overlap with DB4:

- 88.5% of Saudi rows were in ordered runs identical to DB4.
- 506 rows minus 25 duplicates gives 481 rows, matching DB4's size.
- The Saudi dataset was therefore treated as dependent and **not as an independent cross-country validation cohort**.

This is a study-specific integrity finding, not a general statement about the dataset's origin or ownership.

### Egyptian dataset

The reference analysis included 130 ASD and 70 non-ASD records (n = 200). The <code>Class</code> column was not treated as an authoritative reference standard; its reported sensitivity was 0.908 and specificity was 0.743. CAQ-f asked 6.31 of 13 items with zero disagreement with f, but the sample was too small for a certificate. Interpret these analyses as weak-reference results, not diagnostic validation.

## Before reuse or redistribution

1. Open each original dataset landing page and record its current licence, version, author/maintainer, and attribution requirements.
2. For the Saudi dataset, inspect **Data Set Description.pdf** on Kaggle and resolve the licence status.
3. For the Egyptian dataset, verify authorship and licensing on the ScienceDB record.
4. Check whether the licence permits commercial use, derivative works, redistribution, and publication of derived assets.
5. Cite the original dataset records and comply with any access or attribution conditions.
6. Keep raw datasets and any restricted derived material out of this repository unless redistribution is explicitly permitted.

## Literature note

When discussing Thabtah (2019), acknowledge the associated expression of concern. Verify the exact bibliographic details and cite both the original work and the expression-of-concern notice in the manuscript.
