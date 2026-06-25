# Primary 5-Class LCA Solution Memo

Run directory: `outputs/run_20260618_204208`

## Decision

The 5-class LCA solution is treated as the primary manuscript solution. The 4-class solution remains a parsimony/theory sensitivity analysis, and the 6-class solution remains the BIC-preferred sensitivity analysis.

For the 5-class solution, BIC delta = 180.6, entropy = 0.699, minimum weighted modal class proportion = 8.9%.

## Profile Labels

Labels are draft labels based on item-response anatomy. They should be manually inspected before manuscript use.

- Class 4: Limited-asset: weighted modal proportion 8.9%, n =  724, mean APP 0.810.
- Class 3: Relational/contextual rich: weighted modal proportion 29.3%, n = 2180, mean APP 0.877.
- Class 5: Routine/participatory structured: weighted modal proportion 8.9%, n =  775, mean APP 0.821.
- Class 2: Mixed profile: weighted modal proportion 24.4%, n = 2198, mean APP 0.688.
- Class 1: Broadly asset-rich: weighted modal proportion 28.5%, n = 2827, mean APP 0.751.

## Model Set

- Model C: positive functioning outcome ~ primary 5-class latent profile + staged covariates.
- Model D: positive functioning outcome ~ primary 5-class latent profile + total LCA asset count + staged covariates.
- Model E: primary outcome ~ primary 5-class latent profile * single versus comorbid MEB + staged covariates.
- Model F: primary outcome ~ primary 5-class latent profile * age stage + staged covariates, excluding continuous age from the covariate block.

## Count-Adjusted Interpretation

Across primary outcomes and non-reference profiles, the mean absolute profile difference was 23% before total asset-count adjustment and 3.8% after adjustment.

Interpret count-adjusted profile differences as additional classificatory information beyond total asset accumulation, not as causal composition effects.

## QA

- Assignment rows: 8704; expected LCA rows: 8704.
- Missing aid: 0; missing profile: 0.
- Critical model failures: 0; noncritical model failures: 0.
- Prediction range: 0.103 to 0.877.

## Output Files

- `primary_k5_profile_anatomy.csv`
- `primary_k5_class_distribution.csv`
- `primary_k5_adjusted_predictions.csv`
- `primary_k5_profile_probability_differences.csv`
- `primary_k5_count_adjusted_differences.csv`
- `primary_k5_comorbidity_interaction_predictions.csv`
- `primary_k5_age_stage_interaction_predictions.csv`
