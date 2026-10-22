# Semantic network centrality and learning from a physics lecture — code and data

Code and data for *Semantic Network Centrality Captures The Key Concepts For Successful Understanding Of A Science Lecture*.

## Repository structure

```
├── code/            notebooks (.ipynb) and R Markdown (.Rmd)
├── data/
│   ├── raw/         primary data
│   └── processed/   derived data (written by the code)
├── ssvs_results/    SSVS output (written by 02d)
├── figures/         figures (written by the code)
└── environment.yml  Python environment
```

## Setup

```bash
conda env create -f environment.yml
conda activate physics-learning
```

R steps (02d, 06) need R with `here`, `lme4` and `SSVS` (version 2.0.0).

## Pipeline

Run the files from the `code/` folder in this order. Each reads its inputs from `data/raw/`, `data/processed/` or `ssvs_results/`, and writes to `data/processed/`, `ssvs_results/` or `figures/`.

| Step | File | Inputs | Outputs | Paper |
|---|---|---|---|---|
| 01 | `01_Semantic_Centrality.ipynb` | `lecture.csv` | `semantic_centrality.csv` | Methods: semantic centrality |
| 02 | `02_Recall_Count.ipynb` | `lecture.csv`, `recall_text_52.csv` | `sum_sim_df_bert.csv` | Methods: measuring recall |
| 02b | `02b_Derived_Data.ipynb` | `semantic_centrality.csv`, `sum_sim_df_bert.csv`, `concept_matrix_YL.csv`, `concept_matrix_JL.csv`, `essay_rating_results.xlsx` | derived CSVs (see below) | — |
| 02d | `02d_SSVS.Rmd` | `SSVS_input.csv` | `ssvs_results/SSVS_summary.csv` | Methods: SSVS |
| 03 | `03_Semantic_Recall.ipynb` | `cent_recall.csv`, `paired_data.csv` | Figure 1 | Results 1 |
| 04 | `04_Conceptual_Cent.ipynb` | `concept_matrix_YL.csv`, `concept_matrix_JL.csv`, `cent_recall.csv`, `sum_sim_df_bert.csv`, `essay_recall.csv` | Figures 2, 4 | Results 1–2 |
| 05 | `05_Semantic_Essay.ipynb` | `quiz_pre_post.csv`, `essay_recall.csv` | Figure 3 | Results 2 |
| 06 | `06_mixed_logistic_recall.Rmd` | `long_recall_centrality.csv` | mixed-effects logistic regression | Results 1 |
| 07 | `07_Regression_SSVS.ipynb` | `sum_sim_df_bert.csv`, `essay_recall.csv`, `SSVS_summary.csv`, `semantic_centrality.csv`, `conceptual_centrality.csv` | Table 1, Supp. Table 1 | Results 3 |
| 08 | `08_ANOVA_SSVS.ipynb` | `sum_sim_df_bert.csv`, `essay_recall.csv` | Figure 6 | Results 3 |
| 09 | `09_MIP_SSVS.ipynb` | `SSVS_summary.csv` | Figure 5 | Results 3 |

01 and 02 need the `sentence-transformers` model `all-mpnet-base-v2`, which is downloaded on first use (internet access required). All derived files used by 03–09 are included, so 03–09 can be run without 01, 02, 02b and 02d.

## Data files

**Primary data** (`data/raw/`)

| File | Contents |
|---|---|
| `lecture.csv` | Lecture transcript, one sentence per row (138 sentences). |
| `recall_text_52.csv` | Free-recall essays, one column per participant (52 columns), one sentence per row. |
| `quiz_pre_post.csv` | Knowledge-test score (6 items) before and after the lecture; long format with `id` and `time`. |
| `essay_rating_results.xlsx` | Essay ratings. Rater 1: `Total score` row of tab *YL*. Rater 2: `Total Score` row of tab *JL*. |
| `concept_matrix_YL.csv`, `concept_matrix_JL.csv` | Two raters' concept labels for each of the 137 units (1 = concept present). Only the 11 concepts in Supp. Table 3 are used; the other 7 columns are dropped in the code. |

**Derived data** (`data/processed/` unless noted; reproducible with 01, 02, 02b and 02d)

| File | Contents |
|---|---|
| `semantic_centrality.csv` | `unit`, `semantic_centrality` (z-scored degree centrality). |
| `sum_sim_df_bert.csv` | Recall matrix: 52 rows (participants) × 137 columns (units); 1 = recalled. |
| `cent_recall.csv` | Per unit: `scene`, `cent` (semantic centrality), `recall_prob` (proportion of participants who recalled the unit). |
| `conceptual_centrality.csv` | Per unit: `unit`, `n_concepts_avg`, `concept_centrality_z`. |
| `paired_data.csv` | Per participant (`sub` 1–52) and group (`cent` = High/Low semantic centrality): proportion of that group's units recalled. |
| `essay_recall.csv` | Per participant: `id`, `essay_score` (mean of the two raters), `total_recall` (units recalled), `total_recall_prob` (/137), `high_recall_prob` (proportion of high-centrality units recalled). |
| `long_recall_centrality.csv` | One row per participant × unit (52 × 137): `subject`, `unit`, `recall`, `semantic_centrality`, `conceptual_centrality`. |
| `SSVS_input.csv` | SSVS input: `id`, `essay_score`, and recall (0/1) of the 64 units recalled by 6–47 of the 52 participants (columns `IU<k>`). |
| `ssvs_results/SSVS_summary.csv` | SSVS output: marginal inclusion probability (`MIP`) and coefficients per unit (`Variable` = `IU<k>`). |

## Indexing conventions

### Information units

The lecture's 138 sentences form 137 information units, each a sliding window of two consecutive sentences.

| Where | Numbering | Example: the paper's IU 42 |
|---|---|---|
| Paper, `SSVS_summary.csv`, `SSVS_input.csv` (`IU<k>`) | 1–137 | IU 42 |
| `sum_sim_df_bert.csv` columns, `unit` columns, Python lists | 0–136 | column / unit `41` |
| `cent_recall.csv` `scene` | `scene1`–`scene137` | `scene42` |

So IU *k* in the paper = unit *k* − 1 in the data files = `scene`*k*.

### Participants: matched by row order

57 participants were recruited and 5 were excluded, leaving 52. Their IDs run from 1 to 53 with **ID 51 missing**: that participant has no essay rating.

Not every file stores the ID. Participants are matched across files **by position**: the *i*-th participant is the same person in every file, in ascending ID order.

| Position *i* | Participant ID (`essay_recall.csv`, `quiz_pre_post.csv`, `SSVS_input.csv`) | `recall_text_52.csv` column | `sum_sim_df_bert.csv` row (0-based) | `sub` in `paired_data.csv` | `subject` in `long_recall_centrality.csv` |
|---|---|---|---|---|---|
| 1 | 1 | 1 | 0 | 1 | 0 |
| … | … | … | … | … | … |
| 50 | 50 | 50 | 49 | 50 | 49 |
| 51 | **52** | 51 | 50 | 51 | 50 |
| 52 | **53** | 52 | 51 | 52 | 51 |

For positions 1–50 the ID equals the position. From position 51 on they differ by one: `recall_text_52.csv` column 51 and `sub` 51 are participant **ID 52**, and column 52 / `sub` 52 are **ID 53**.

Do not join files on these column labels or on `sub`/`subject` as if they were participant IDs. Use row order, or the `id` column where present.

## Analysis notes

- **High vs. low centrality:** units with centrality z > 0 are "high", z ≤ 0 "low". Semantic: 74 high / 63 low. Conceptual: 72 high / 65 low.
- **Recall threshold:** a lecture unit counts as recalled if any two-sentence window of the essay has SBERT cosine similarity > 0.72 with it.
- **Inter-rater reliability:** concept labels, Krippendorff's α (nominal) = .521. Essay scores, Krippendorff's α (ordinal) = .627. Both are computed in the code (04 and 02b).
- **SSVS:** R package `SSVS` (version 2.0.0; Bainter et al., 2020), prior inclusion probability 0.66, 50,000 iterations including 10,000 burn-in, seed 1234. 02d also reruns SSVS with two other seeds to check stability.
- **Units used in Table 1 and Figure 6:** units with MIP > .66 (IU 121, 114, 106, 71) enter Table 1 (Model 1) and Figure 6A. Units with MIP > .50 (17 units) enter Supp. Table 1 (Model 2), with adjacent pairs (77 & 78, 105 & 106, 113 & 114) combined. Figure 6B groups participants by how many of IU 121 and 114 they recalled.
