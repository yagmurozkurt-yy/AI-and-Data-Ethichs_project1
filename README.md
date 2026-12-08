# Predicting Road Casualty Severity in Great Britain (2025)

**Course:** AIDE2107  
**Group:** 11

## Project Overview

This project investigates how well road casualty severity can be predicted using the 2025 STATS19 road safety dataset published by the UK Department for Transport.

The main research question is:

**How much predictive information is lost when detailed personal and casualty characteristics are replaced with broader categories?**

To investigate this, we compare two Decision Tree classifiers using the same train-test split:

- **Detailed model:** Uses exact age, recorded sex, casualty role, detailed road-user type, broad transport mode, and speed-limit band.
- **Minimized model:** Uses age group, broad transport mode, and speed-limit band.

The detailed model achieves a Macro-F1 score of approximately **0.336**, while the minimized model achieves approximately **0.322**. The smallest observed group size based on the selected predictor combinations increases from **k = 1** to **k = 13** after generalization.

## Dataset

The project uses three 2025 STATS19 CSV tables:

- Casualty data
- Collision data
- Vehicle data

The casualty table provides the target variable, recorded casualty severity:

- Fatal
- Serious
- Slight

The three original CSV files are **not included in this repository**. They are automatically downloaded from the official Department for Transport source when the notebook is run for the first time.

The notebook verifies the downloaded files using their expected SHA-256 hashes before processing them.

**Geographical scope:** Great Britain.  
**Data source:** UK Department for Transport.

## Methodology

The project follows these main stages:

1. **Data extraction and profiling:** Download the three source tables, verify their checksums, and inspect their structure.
2. **Data preparation:** Clean and join the casualty, collision, and vehicle tables.
3. **Data validation:** Check duplicates, missing or unknown values, join results, and row counts.
4. **Feature engineering:** Create age groups, road-user categories, and speed-limit bands.
5. **Train-test splitting:** Keep casualties from the same collision together using a group-based split to reduce data leakage.
6. **Model training:** Train a majority-class baseline and two Decision Tree classifiers.
7. **Model evaluation:** Compare Accuracy and Macro-F1 scores.
8. **Explainability:** Use permutation importance and individual decision paths.
9. **Ethics and privacy:** Examine group-level performance, privacy risks, and the effect of feature generalization.

## Model Configuration

Both Decision Tree models use:

- Maximum depth: 6
- Minimum samples per leaf: 80
- Balanced class weights
- Random state: 42

The evaluation uses the same collision-based train-test split for all models.

## Main Results

| Model | Accuracy | Macro-F1 |
|---|---:|---:|
| Majority baseline | 0.769 | 0.290 |
| Detailed Decision Tree | 0.471 | 0.336 |
| Minimized Decision Tree | 0.438 | 0.322 |

Although the majority baseline has the highest accuracy, the Decision Trees achieve higher Macro-F1 scores. Macro-F1 is particularly useful because it gives equal importance to all three severity classes.

The minimized model has a slightly lower Macro-F1 score than the detailed model, while its selected predictor combinations have a larger minimum group size.

These results illustrate a trade-off between predictive performance and reducing the detail of the information used by the model.

## Repository Structure

```text
Road-Casualty-Severity/
│
├── README.md
├── requirements.txt
├── Contribution_statement.md
├── prompts.md
├── Group11_Report.pdf
├── .gitignore
│
├── notebooks/
│   └── STATS19.ipynb
│
├── docs/
│   ├── datasheet.md
│   ├── model_card.md
│   └── threat_map.md
│
└── results/
    ├── confusion.csv
    ├── fairness.csv
    ├── raw_profile.csv
    ├── row_flow.csv
    └── summary.json
```

The notebook creates the `data/raw`, `data/staging`, and `data/curated` directories locally when it runs. These generated CSV files are excluded from Git through `.gitignore`.

## How to Reproduce the Results

### Requirements

- Python 3.12
- Internet connection for downloading the source CSV files

### Installation

Clone or download this repository and open a terminal in its root directory.

Install the required packages:

```bash
python -m pip install -r requirements.txt
```

Start JupyterLab:

```bash
jupyter lab
```

Open:

```text
notebooks/STATS19.ipynb
```

Run all notebook cells in order.

The notebook downloads and verifies the original STATS19 files, prepares the analytical tables, trains the models, evaluates their performance, and generates the result files.

## Ethics, Privacy, and Responsible Use

The project includes additional documentation and checks:

- **Fairness analysis:** Compares model performance across recorded sex and age groups.
- **Privacy analysis:** Examines the smallest groups formed by selected predictor combinations.
- **Datasheet:** Describes the dataset, its preparation, limitations, and provenance.
- **Model card:** Documents model configuration, evaluation results, and limitations.
- **Threat map:** Identifies privacy and security risks throughout the data pipeline.

This model is developed for educational and analytical purposes only. It is not intended for individual casualty triage, enforcement decisions, or real-world operational use.

The results are based on a single train-test split and should not be interpreted as proof of causal relationships or general performance on future data.

## Project Documentation

- `Group11_Report.pdf`: Final project report.
- `docs/datasheet.md`: Dataset documentation.
- `docs/model_card.md`: Model documentation.
- `docs/threat_map.md`: Privacy and security threat analysis.
- `prompts.md`: Record of AI assistance and technical checks.
- `Contribution_statement.md`: Individual contribution statements.

## Data Source and Licence

UK Department for Transport – STATS19 Road Safety Open Data:

https://www.gov.uk/government/statistical-data-sets/road-safety-open-data

The data contains public sector information licensed under the Open Government Licence v3.0:

https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/
