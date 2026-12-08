# Model card · 2025 STATS19

## Intended use

Three-class classification for classroom analysis of Great Britain police-reported casualty severity (Fatal, Serious, Slight). The models are exploratory and are not suitable for individual triage, enforcement, or operational decisions.

## Models and inputs

The minimized decision tree uses three predictors from the curated table: `age_group`, broad road-user `mode`, and `speed_band` (derived from the posted speed limit in mph). The detailed comparison tree uses `age_exact`, recorded `sex`, `role`, `road_user`, `mode` and `speed_band` from the staging dataframe. Thus, sex and detailed attributes are used by the comparison model, but are not columns in the curated `model_table.csv`.

Both trees use a one-hot encoder followed by `DecisionTreeClassifier` with `class_weight='balanced'`, `max_depth=6`, `min_samples_leaf=80` and `random_state=42`. The encoder and models are fitted on training rows only. The split is grouped by collision (`test_size=0.2`, `random_state=42`): 102,283 training casualties and 25,600 test casualties. Collision IDs are disjoint across the two partitions. Macro-F1 gives each severity class equal weight.

## Data checks

The 2025 casualty, collision and vehicle source tables contain 127,883, 101,525 and 183,948 rows respectively. The casualty source has no exact duplicate rows. All 127,883 casualties have a valid target; both joins have zero unmatched keys and do not multiply rows. Unknown ages are retained as a separate category. The model feature list excludes the target and injury-derived fields.

## Test performance

| Model | Accuracy | Macro-F1 |
|---|---:|---:|
| Majority-class baseline | 0.769 | 0.290 |
| Detailed tree | 0.471 | 0.336 |
| Minimized tree | 0.438 | 0.322 |

The baseline's higher accuracy reflects the large Slight class and should not be read as better performance across all classes. Class weighting is used for the trees; leaf frequencies are not calibrated probabilities.

## Group audit of the minimized tree

The following group results are calculated from the minimized tree's predictions on the test set. Among children aged 0–17, Fatal recall was 0/29. Among people aged 65+, Fatal recall was 90/91, while overall accuracy for that age group was only 5.7%. For recorded female and male groups, macro-F1 was 0.322 and 0.313 respectively (9,759 and 15,548 test cases). The 293 unknown-sex cases contained no Fatal cases. These results warrant investigation; one split does not establish whether a model is fair or discriminatory.

## Feature importance and errors

Permutation importance for the minimized tree (five repeats, macro-F1 scoring) gave an average score decrease of 0.0373 for `mode`, +0.0004 for `age_group`, and −0.0043 for `speed_band`. A negative decrease means shuffling that feature slightly improved the score on this particular split; it does not prove the feature is never used by individual tree paths.

The confusion matrix has 176 true Fatal predictions. There were 6,432 false Fatal predictions (Fatal predictions for casualties whose recorded class was Serious or Slight). The notebook also traces three individual predictions, including an incorrect prediction.

## Limitations and cautions

The data cover one reporting year and police-reported collisions only. Underreporting, the single-year sample and the lack of an external test set limit generalization. Group metrics can be unstable for small groups, and the group audit is not a complete fairness assessment. The model should not be used to make decisions about individuals, emergency response, or enforcement.
