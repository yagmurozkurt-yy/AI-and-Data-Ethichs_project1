# Datasheet · 2025 STATS19

## Dataset and scope

This project uses the 2025 Department for Transport STATS19 police-reported road casualty data for Great Britain. The three source tables contain 127,883 casualty rows × 24 columns, 101,525 collision rows × 44 columns, and 183,948 vehicle rows × 32 columns. The target is the recorded casualty severity: 1,538 Fatal, 27,758 Serious and 98,587 Slight. Northern Ireland is outside the dataset scope. These records describe reported collisions; reporting and coverage limitations apply.

Source CSVs are downloaded from the Department for Transport publisher. The notebook pins and verifies the SHA-256 digest of each source file before reading it. It also checks that every source row is from 2025 and records data types, blank counts and numeric −1 counts in `results/raw_profile.csv`.

## Processing and validation

The notebook follows an ETL process: extract and hash the raw CSVs, transform them in pandas, then write staging and curated outputs. Exact duplicate rows are removed; the notebook confirms there are none in the casualty source. Rows are retained only when `casualty_severity` is 1, 2 or 3. The casualty key is the combination of `collision_index`, `vehicle_reference` and `casualty_reference`. Collision data are joined on `collision_index` to add the posted `speed_limit`; vehicle data are joined on `collision_index` and `vehicle_reference` to add `vehicle_type`. Both joins are validated as many-to-one and report zero unmatched keys. The row count remains 127,883 at every processing step, so neither join multiplies rows.

Age values outside 0–120 are treated as unknown. Unknown age, sex, role and road-user values are retained as explicit categories rather than silently dropped. A zero value is not globally treated as missing; the notebook specifically converts the `-1` sentinel for `casualty_type` when deriving `road_user`. `speed_band` is derived from the posted speed limit in mph; it is not a measurement of the vehicle's actual travel speed.

## Staging data and model tables

The staging dataframe retains the original casualty columns and adds derived fields and joined collision/vehicle information. It is written to `data/staging/clean.csv` and should remain local rather than be published.

The curated `data/curated/model_table.csv` is a separate, minimized table. It contains only `age_group`, `mode`, `speed_band` and `casualty_severity`. In particular, it excludes exact age, recorded sex, detailed role/type fields, source identifiers and the original detailed location/time fields.

The notebook also trains a separate detailed comparison tree directly from the staging dataframe. Its feature list is `age_exact`, `sex`, `role`, `road_user`, `mode` and `speed_band`. Therefore, recorded sex and more detailed attributes are used in that comparison model and in the group audit, even though they are not included in the curated model table. This distinction should be preserved when describing the project's data minimization.

## Split and limitations

Casualties from the same collision are kept in the same partition using `GroupShuffleSplit` (`test_size=0.2`, `random_state=42`). This produces 102,283 training rows and 25,600 test rows, with disjoint collision IDs. The one-hot encoder and decision trees are fitted using training rows only. The feature allowlist excludes the target and injury-derived fields from predictors.

Detailed combinations can still be identifying. The notebook's simple group-size check reports a minimum group size of 1 and 1,747 singleton groups for the detailed feature combination (`age_exact`, `sex`, `role`, `road_user`, `mode`, `speed_band`). For the curated feature combination (`age_group`, `mode`, `speed_band`), the minimum group size is 13 and there are no singleton groups. This is a limited uniqueness check, not a guarantee of anonymity. Keep staging data local and publish only appropriately aggregated outputs.

Publisher: https://www.gov.uk/government/statistical-data-sets/road-safety-open-data

Licence: https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/

KVKK: https://www.kvkk.gov.tr/Icerik/6649/Personal-Data-Protection-Law
