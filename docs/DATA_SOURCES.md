# Dataset provenance, interpretation, and licensing

The notebook reads public datasets attached by the user in Kaggle or placed under the configured local input root. **No raw dataset is stored or redistributed in this repository.** Access, attribution, permitted use, and redistribution are controlled by each source's own terms; they are not granted by this repository.

Before publication or reuse, verify the current licence, version, authorship, and attribution requirements at each original source.

## Kaggle inputs

| Dataset | Contents described by the notebook | Provenance and licence notes |
|---|---|---|
| [Autism Dataset](https://www.kaggle.com/datasets/prajwalpratapyadav/autism-dataset) | Six Q-CHAT-10 / AQ-10 screening files; their labels follow questionnaire scoring rules. | Public screening files commonly attributed to the ASDTests app (Thabtah 2019). See the Kaggle page for its licence. The Thabtah 2019 article has an expression of concern; cite and acknowledge it. |
| [Additional Dataset](https://www.kaggle.com/datasets/prajwalpratapyadav/additional-dataset) | OSF 4pd2m adult AQ-10 sample; Polish Q-CHAT-25 with community diagnoses. | Notebook cites Gollwitzer et al. 2019, PNAS, DOI [10.1073/pnas.1911460116](https://doi.org/10.1073/pnas.1911460116), and Mendeley Data DOI [10.17632/tmpkt2mfkg.2](https://doi.org/10.17632/tmpkt2mfkg.2). Verify the OSF project and Mendeley record terms before reuse. |
| [ASD Screening Data for Toddlers in Saudi Arabia](https://www.kaggle.com/datasets/asdpredictioninsaudi/asd-screening-data-for-toddlers-in-saudi-arabia) | Saudi Q-CHAT-10, 506 records. | No DOI was identified in the notebook; the licence was shown as **Unknown** on Kaggle in the reference review. Resolve licensing from the dataset description before use or redistribution. |
| [Egyptian ASD Symptomatic Dataset](https://www.kaggle.com/datasets/prajwalpratapyadav/egyptian-asd-symptomatic-dataset) | 13 M-CHAT-R items and the initial clinical diagnosis for 200 children. | ScienceDB DOI [10.57760/sciencedb.20788](https://doi.org/10.57760/sciencedb.20788). Verify the author information and licence on the ScienceDB record. |

## Reference-run audit qualifications

### Primary Autism Dataset

The notebook treats the six Q-CHAT-10 / AQ-10 files as screening data whose labels follow the questionnaire scoring rule. Such labels are **not independent diagnoses**. They are used for label-provenance audits, item-efficiency, calibration, and shift analyses according to the notebook's contribution gate.

The cited Thabtah (2019) paper has an expression of concern: DOI [10.1177/1460458220948624](https://doi.org/10.1177/1460458220948624). A manuscript citing the original article must acknowledge the notice.

### Additional Dataset

The notebook identifies two distinct components: an adult AQ-10 sample from OSF project 4pd2m and a Polish Q-CHAT-25 sample with community diagnoses. The OSF archive's licence is not stated in the notebook; check the project page. The notebook says only the anonymised Study 1 file is analysed. The Mendeley record is cited as DOI 10.17632/tmpkt2mfkg.2; verify the current licence there.

### Saudi dataset

The reference audit found substantial overlap with DB4:

- 88.5% of Saudi rows were in ordered runs identical to DB4.
- 506 rows minus 25 duplicates gives 481 rows, matching DB4's size.
- The Saudi dataset is therefore treated as dependent and **not as an independent cross-country validation cohort** in the reference analysis.

This is a study-specific data-dependence finding, not a claim about ownership or the dataset's original collection process.

### Egyptian dataset

The notebook uses 13 M-CHAT-R items and the initial clinical diagnosis for 200 children. The reference summary treats the dataset's <code>Class</code> field as a weak reference rather than authoritative ground truth. The reported comparison (sensitivity 0.908, specificity 0.743) is not a basis for diagnostic-validity claims. The cohort is exploratory.

## Privacy and output handling

The notebook documents these handling rules:

- No attempt is made to identify or link individuals.
- Identifier columns are used only to detect duplicates.
- Outputs are aggregate tables and figures.
- Subgroups smaller than 30 people are not analysed for fairness or differential item functioning.
- Raw rows are never written to <code>paper_assets/</code>.

## Before reuse or redistribution

1. Read the current licence on each Kaggle dataset page.
2. Resolve the Saudi dataset's **Unknown** licence using its Data Set Description PDF and source maintainer.
3. Verify authorship and licence details on the Egyptian ScienceDB record.
4. Check the OSF project page and Mendeley record for use and redistribution conditions.
5. Determine whether the terms permit commercial use, derivative works, redistribution, and publication of derived assets.
6. Cite the original dataset and research sources; comply with attribution and access conditions.
7. Do not commit raw data or restricted derived files unless redistribution is explicitly permitted.

## Separate software licensing

No software licence is currently included in this repository. Dataset terms do not determine the licence for the notebook code, and a public GitHub repository is not automatically open-source licensed. A repository licence should be selected only after code ownership and contributor permissions are confirmed.
