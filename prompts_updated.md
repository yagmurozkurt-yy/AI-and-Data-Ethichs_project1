# AI Assistance Log

**Course:** AIDE2107  
**Project:** Predicting Road Casualty Severity in Great Britain  
**Group:** 11  
**Dataset:** 2025 STATS19

> This document is a retrospective summary of AI-assisted questions and support. The questions below are paraphrased summaries, not a verbatim transcript of the conversations.

## 1. Dataset selection and preparation

**User prompt (summary):** Which STATS19 files should be used for the 2025 analysis?

**AI assistance:** Explained the roles of the 2025 casualty, collision, and vehicle tables, and why the casualty table is the main table for predicting individual casualty severity.

**User prompt (summary):** Can the casualty and vehicle tables be joined using only the collision ID?

**AI assistance:** Explained that a collision can involve multiple vehicles and that the vehicle join needs both collision ID and vehicle reference. The collision table can be joined using collision ID.

**User prompt (summary):** Can we go through the notebook cells one by one and explain what each part does?

**AI assistance:** Helped the student open and work through `STATS19.ipynb`, explaining the data-loading, cleaning, joining, and validation code step by step.

**User prompt (summary):** How can I check whether the dataset contains missing values, and what do the results mean?

**AI assistance:** Explained how to inspect missing values and how to interpret the missing `age` values separately from categorical fields that use an `Unknown` category.

**Student action and checks:** The student opened the notebook on their own computer, ran the notebook cells sequentially, and shared the resulting outputs for discussion. The student reviewed the row counts, duplicate check, join results, and missing-value summary.

## 2. Train-test split and model evaluation

**User prompt (summary):** Why should casualties from the same collision be kept together when splitting the dataset?

**AI assistance:** Explained that records from the same collision may share information and that a group-based split helps reduce data leakage by keeping each collision in only one subset.

**User prompt (summary):** What does the `NameError: name 'd' is not defined` error mean, and how can I fix it?

**AI assistance:** Explained that the notebook's earlier data-preparation cells need to be run before later cells that use `d`.

**User prompt (summary):** Is accuracy enough when most casualties belong to the Slight class? What does Macro-F1 measure?

**AI assistance:** Explained the majority-class baseline, class imbalance, precision, recall, F1-score, and why Macro-F1 gives equal weight to Fatal, Serious, and Slight classes.

**Student action and checks:** The student ran the model-training and evaluation cells and shared the printed results. The results discussed included the majority baseline, detailed Decision Tree, and minimized Decision Tree scores.

## 3. Model explainability (XAI)

**User prompt (summary):** How should permutation importance and individual decision paths be interpreted?

**AI assistance:** Explained how permutation importance measures the change in model score after shuffling a feature, including why a negative importance value can occur. It also explained how to read the rules along an individual decision path.

**User prompt (summary):** How does the Decision Tree make a prediction, and what do `max_depth=6` and `min_samples_leaf=80` mean?

**AI assistance:** Explained tree splits, leaf predictions, the role of the two complexity settings, and the difference between a model's learned associations and causal explanations.

**Student action and checks:** The student ran the explainability cell and shared the permutation-importance values and three example prediction paths. The outputs were reviewed together, including correct and incorrect predictions.

## 4. Fairness, privacy, and responsible use

**User prompt (summary):** Can overall accuracy establish that a classifier treats demographic groups fairly?

**AI assistance:** Explained why model performance should also be examined across recorded-sex and age groups, using metrics such as Macro-F1 and class-specific Fatal recall. It also explained that group sizes and class imbalance affect interpretation.

**User prompt (summary):** How do I calculate k for selected quasi-identifiers and compare the detailed and generalized feature sets?

**AI assistance:** Explained that group sizes are counted for each combination of selected quasi-identifiers and that the smallest group size is reported as k. It also explained the limits of this check and why it does not by itself prove complete anonymity.

**Student action and checks:** The student shared the fairness and privacy code from the notebook for explanation. The group-level metrics and privacy results were intended to be checked from the notebook outputs.

## 5. Documentation and project submission

**User prompt (summary):** Can the README be revised to match the actual folder and file structure in the project ZIP?

**AI assistance:** Helped prepare a README draft describing the project, data source, methods, results, repository structure, and reproduction steps.

**User prompt (summary):** How should the contribution statement be completed for a project completed by two students?

**AI assistance:** Helped describe the division of work while acknowledging that the project was conducted collaboratively.

## 6. AI use and student contribution

AI assistance was used to support understanding, code explanation, troubleshooting, interpretation of model outputs, and preparation of project documentation.

The student worked with the notebook on their own computer and personally ran the notebook cells, reviewed the outputs, and shared results for explanation and discussion. AI assistance with code explanations or interpretation should not be described as independent execution or verification by the assistant.

The project work and decisions were carried out by the student team. Individual responsibilities, additional checks, and signatures are documented in `Contribution_statement.md`.

## 7. Important note

This log summarizes the AI-assisted support described above. It is not a verbatim chat transcript. Any statement about work performed or checks completed should be retained only if it accurately reflects what the students actually did.
