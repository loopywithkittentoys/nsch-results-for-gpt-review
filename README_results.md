# Results for GPT Review

This folder contains curated analysis outputs for the NSCH positive developmental functioning paper. It is designed for GPT, collaborators, or reviewers to read the results without needing raw data, model objects, or Mplus intermediate files.

## Study Focus

Among U.S. children and adolescents aged 6-17 with parent-reported current mental, emotional, or behavioral conditions, this analysis examines ecological asset profiles and their associations with preserved positive developmental functioning.

The primary outcomes are:

- Curiosity: interest and curiosity in learning new things.
- Task persistence: working to finish tasks started.
- Self-regulation: staying calm and in control when facing a challenge.

The NSCH three-item flourishing composite is treated as a summary measure of NSCH-measured positive developmental functioning, not as a complete theoretical measure of child flourishing.

## Primary Analysis

The primary latent class analysis uses 14 ecological asset indicators among children with current narrow MEB risk. The primary manuscript solution is a 5-class LCA solution.

The five draft profile labels are:

- Limited-asset
- Relational/contextual rich
- Routine/participatory structured
- Mixed profile
- Broadly asset-rich

Profile labels are based on item-response/profile anatomy and should be interpreted descriptively.

## Recommended Reading Order

Read the files in this order:

1. `memos/primary_k5_results_memo.md`
2. `tables/table1_sample_risk_domain_hierarchy.csv`
3. `tables/table2_lca_solution_comparison.csv`
4. `tables/table3_primary_k5_profile_summary.csv`
5. `tables/table3_primary_k5_profile_anatomy_wide.csv`
6. `tables/table4_primary_k5_adjusted_predictions.csv`
7. `tables/table4_primary_k5_profile_differences.csv`
8. `figures/figure_primary_k5_anatomy_heatmap.png`
9. `figures/figure_primary_k5_adjusted_predictions.png`
10. `figures/figure_primary_k5_count_adjusted_differences.png`
11. `figures/figure_primary_k5_comorbidity_self_regulation.png`
12. `qa/primary_k5_qa.csv`
13. `qa/primary_k5_uncertainty_comparison_summary.csv`
14. `qa/alternative_lca_selected_solution_summary.csv`
15. `qa/alternative_lca_qa_summary.csv`

## What Each Folder Contains

`tables/` contains manuscript-ready main and supplement tables.

`figures/` contains the main analysis figures for profile anatomy, adjusted predicted probabilities, count-adjusted profile differences, and comorbidity-specific self-regulation.

`memos/` contains short interpretation notes for the primary 5-class solution, classification uncertainty, alternative LCA sensitivity, and manuscript table package.

`qa/` contains checks showing whether assignments, predictions, posterior probabilities, and alternative LCA models were usable.

## Main Questions to Answer

When reviewing these outputs, focus on:

- What positive developmental functioning domains are preserved among children with current MEB risk?
- What ecological asset profiles emerge?
- Why is the 5-class solution used as the primary solution?
- How do profiles differ in adjusted predicted probabilities of curiosity, task persistence, and self-regulation?
- Do profile differences remain after adjusting for total asset count?
- Does classification uncertainty alter the conclusions?
- Do broader MEDB and school-engagement alternative LCA sensitivity checks support or challenge the main story?

## Interpretation Rules

Do not interpret these results causally.

Avoid wording such as:

- Profiles cause positive functioning.
- Asset configurations independently produce flourishing.
- The LCA classes are natural or fixed population types.

Prefer wording such as:

- Profiles are associated with positive developmental functioning.
- Profiles distinguish children with different probabilities of preserved functioning.
- Results are consistent with ecological asset and positive youth development frameworks.
- Count-adjusted analyses suggest that much of the profile difference reflects total asset accumulation.
- Profile patterning provides additional classificatory information beyond asset count, but should not be interpreted as an independent causal mechanism.

## Important Caveats

- The data are cross-sectional.
- All key measures are parent-reported.
- MEB conditions are parent-reported current conditions, not clinical diagnoses.
- Self-regulation overlaps conceptually with ADHD/behavioral risk.
- The primary 5-class solution has moderate entropy, so classification uncertainty was checked.
- Posterior-probability weighted sensitivity showed small differences from most-likely class results.
- Alternative LCA sensitivity models use 4-class solutions and should be treated as supplement/supporting evidence, not replacements for the primary 5-class solution.

## Suggested GPT Task

Use these results to produce:

1. A Results-section outline.
2. A plain-language summary of the main findings.
3. Draft table and figure captions.
4. A list of overclaims to avoid.
5. Recommended academic wording for the manuscript.
