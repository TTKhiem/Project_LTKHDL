# PhishGuardVN: Vietnamese URL Phishing Analysis

PhishGuardVN is a CSC17104 Programming for Data Science project using the public PhishVN URL dataset. It combines dataset exploration, five observational research questions, and a domain-aware phishing classification study. The results describe this dataset and are not a production URL safety service.

## Team and ownership

| Member | Student ID | Responsibilities |
|---|---:|---|
| Tiết Trọng Khiêm | 24127058 | Data card, Q1–Q2 |
| Lê Kiến Quốc | 24127115 | Data quality and preprocessing, Q3–Q4 |
| Trịnh Tấn Phát | 24127485 | Auxiliary data, Q5–Q6 |

Each member should be prepared to explain the full analysis, including work owned by other members.

## Dataset and attribution

The project uses [PhishVN, Mendeley Data version 4](https://data.mendeley.com/datasets/b97hxbxtpd/4), DOI [10.17632/b97hxbxtpd.4](https://doi.org/10.17632/b97hxbxtpd.4), contributed by Thai Nguyen Vu of the University of Transport and Communications — Ho Chi Minh City Campus. The dataset is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribute the dataset author and relevant upstream sources when reusing the data.

| Dataset | Local file | Rows | Observed columns | Observation grain |
|---|---|---:|---:|---|
| Main | `data/raw/vn_compphish.csv` | 53,116 | 28 | One URL per row |
| Auxiliary | `data/raw/abuse_type.csv` | 36,706 | 3 | One URL per row |

The open archive used for the analysis is `PhishVN_v3.1.0_open.zip`; the Mendeley v4 record describes a documentation-only update with unchanged data files. Its manifest was checked before extracting the two CSVs. The observed main file has 28 columns, while the release overview describes 21 lexical features plus labels and split information. The notebooks record the actual header rather than forcing the file to match the shorter description.

The main target is `label` (`1 = phishing`, `0 = benign`). The source also provides `train`, `val`, and `test` partitions and confidence tiers `gold`, `silver`, and `bronze`. All bronze rows in this release are labeled phishing, so results can reflect source and tier composition. The auxiliary value `unknown` is intentional and is retained as a category. The source identifies `is_https` as a collection artifact; analyses treat it as an observed association and do not make a causal claim.

Raw data and archives stay local and are excluded from Git. Download the open archive from the Mendeley record and place only `vn_compphish.csv` and `abuse_type.csv` in `data/raw/`. Do not use the separate results bundle for these notebooks.

## Related work

The dataset article is Vu (2026), [*PhishVN: A time-stamped Vietnamese URL phishing dataset with impersonation-scenario labels and confidence tiers*](https://doi.org/10.1016/j.dib.2026.113195). The author also maintains a [public repository](https://github.com/vuthainguyen1602/phishvn) with dataset documentation, processing code, model baselines, audits, benchmarks, and [notebooks](https://github.com/vuthainguyen1602/phishvn/tree/master/notebooks). The public repository describes Logistic Regression and Random Forest URL baselines with multiple seeds and bootstrap intervals, plus broader random-split, temporal, and cross-dataset benchmark protocols.

Q1–Q5 address course-specific questions about URL structure, HTTPS associations, TLDs, repeated domains, and auxiliary metadata. The public baseline uses Logistic Regression and Random Forest with multiple seeds and bootstrap intervals; the repository also documents broader random, temporal, and cross-dataset benchmark protocols. Q6 is a course-scale comparison of a Dummy baseline, Logistic Regression, and Random Forest on the selected local release. It uses domain-grouped cross-validation within `train`, selects an operating threshold on `val`, and evaluates the locked model on `test`. These protocols are not like-for-like, so the reported scores are not compared directly and the project does not claim to reproduce or improve on the public benchmark.

## Research questions

| ID | Question | Owner |
|---|---|---|
| Q1 | Within comparable URL-length and TLD groups, which URL-structure features differ by label, and are the differences robust? | Tiết Trọng Khiêm |
| Q2 | How is HTTPS associated with phishing labels before and after stratifying by TLD and URL length? | Tiết Trọng Khiêm |
| Q3 | Does TLD add information after URL structure is known, and how robust is that information to grouping choices? | Lê Kiến Quốc |
| Q4 | Do URLs in the source-provided `dom` groups show different phishing rates from singleton groups after accounting for TLD? | Lê Kiến Quốc |
| Q5 | How consistent is the auxiliary abuse metadata with main labels under URL and hostname matching rules? | Trịnh Tấn Phát |
| Q6 | Can URL-structure and TLD features classify phishing versus benign URLs at intake on unseen domains? | Trịnh Tấn Phát |

## Findings

- **Q1 — URL structure:** Among 33,594 URLs in 34 comparable TLD-by-length groups, mean unweighted Cliff’s delta was 0.432 for subdomain count (positive in all 34 groups) and 0.356 for special-character ratio (positive in 29 groups). Path/query measures were sparse, and entropy changed direction in the gold/silver sensitivity analysis.
- **Q2 — HTTPS:** The raw phishing share was 9.10% for HTTPS and 71.72% for non-HTTPS. The TLD/length-adjusted Mantel–Haenszel odds ratio was 0.274 (domain-bootstrap 95% CI 0.153–0.417) among strata with adequate controls. Tier and source patterns make HTTPS unsuitable as a safety rule.
- **Q3 — TLD:** In domain-grouped five-fold validation, AUC increased from 0.9374 with URL structure alone to 0.9596 with TLD category and 0.9640 with rare-TLD groups. Extreme raw TLD rates also reflect source and confidence-tier composition.
- **Q4 — Repeated domains:** The mean per-domain phishing rate was 98.82% for repeated `dom` values and 15.79% for singletons. The TLD-standardized difference was 72.77 percentage points. The 11+ URL group had a 12.09% phishing rate, so the relationship was not monotonic. The source `dom` field was not independently validated against the Public Suffix List.
- **Q5 — Auxiliary metadata:** Normalized URL matching covered all 36,706 auxiliary rows, while exact-string matching covered 0.632%. `unknown` represented 89.0% of auxiliary rows. Because this table covers phishing URLs only, the result is an internal key/consistency audit, not independent label validation.
- **Q6 — Classification:** Random Forest led the Dummy baseline and Logistic Regression in domain-grouped CV (average precision 0.9827 versus 0.7019 and 0.9803). At the F2-selected validation threshold of 0.052, held-out test average precision was 0.9781 and ROC-AUC was 0.9719. Precision was 75.7%, recall 99.6%, and F1 0.860. The model missed 20 phishing URLs and flagged 1,630 of 3,845 benign URLs, a 42.4% false-positive rate (specificity 57.6%). Train, validation, and test phishing prevalence was 70.2%, 78.5%, and 57.0%, respectively, so the validation threshold may not transfer.

These results are dataset-specific. Source bias, confidence tiers, class prevalence, repeated hosting, and partition shift limit generalization. Predictive associations and feature importance do not establish causation or real-world phishing probabilities. See the notebooks for methods, uncertainty, robustness checks, visualizations, and detailed limitations.

## Environment and run order

The declared environment uses Python 3.11. From the repository root:

```bash
conda env create -f environment.yml
conda activate phishguard-vn
python -m ipykernel install --sys-prefix --name phishguard-vn --display-name "Python (phishguard-vn)"
python -m jupyter lab
```

Run notebooks in this order:

1. `notebooks/01_collection_exploration.ipynb`
2. `notebooks/02_analysis_q1_q2.ipynb`
3. `notebooks/02_analysis_q3_q4.ipynb`
4. `notebooks/02_analysis_q5.ipynb`
5. `notebooks/03_ml_question.ipynb`

Run Jupyter from the repository root. The notebooks load data from `data/raw/`; `src/data_io.py` and `src/url_utils.py` contain shared, non-mutating helpers. Q6 was rerun from top to bottom with Python 3.11.18 in a temporary environment created from `environment.yml`; the environment was removed after execution. The saved notebook outputs are from this Python 3.11 run.