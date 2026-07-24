# quantitative_analysis.py

`quantitative_analysis.py` runs the quantitative analysis used in this study. It combines manual checklist scores with automatic comparisons between generated ER schemas and the gold-standard model.

## Usage

Install the project dependencies and run from the repository root:

```bash
python3 -m pip install -r requirements.txt
python3 scripts/quantitative_analysis.py
```

Use a different repository location or change the number of permutation tests with:

```bash
python3 scripts/quantitative_analysis.py --root /path/to/repository --permutations 5000
```

The default analysis expects the repository layout documented in the root `README.md`. It analyzes 18 outputs: 2 models × 3 prompting strategies × 3 requirements scenarios.

## Inputs

- `analysis/<model>/scenario_<id>/<prompt>.md`: manually completed checklists with 26 criteria in six dimensions.
- `raw_outputs/<model>/scenario_<id>/<prompt>.json`: generated model responses containing the final schema.
- `reference_model/gold_standard.json`: scenario 1 gold standard and additions for scenarios 2 and 3.

Entity and attribute aliases are canonicalized before structural comparison. The script reports entity, attribute, relation, and cardinality metrics, plus ROUGE-L and BLEU-4 as secondary lexical measures.

## Gold-standard comparison

`materialize_gold()` builds the reference schema for all three scenarios from `reference_model/gold_standard.json`. The file stores the complete schema for scenario 1 and the additions introduced by scenarios 2 and 3; the function cumulatively applies those additions so each generated schema is compared with the appropriate scenario-specific reference.

`reference_metrics()` then compares every generated schema with its reference and produces:

- entity precision, recall, and F1;
- attribute precision, recall, and F1, using canonical names and fuzzy matching within the same entity for minor naming variations;
- relation precision, recall, and F1, based on unordered entity pairs;
- cardinality accuracy for relations that occur in both schemas;
- `Structural F1`, the mean of entity, attribute, and relation F1;
- `ROUGE-L` and `BLEU-4` computed over canonical sequences of schema features.

Structural metrics are the primary measures because they evaluate the ER design itself: which entities, attributes, and relationships were recovered, and whether their cardinalities agree. The canonicalization step makes comparisons less sensitive to formatting and common aliases, while still measuring structural content.

ROUGE-L and BLEU-4 are auxiliary lexical-overlap measures. They compare sequences of canonical feature tokens, using longest-common-subsequence overlap and n-gram overlap respectively. Consequently, they can penalize equivalent schemas when the same information is represented in a different order or with a different but valid decomposition. Conversely, token overlap does not by itself establish that relationships or constraints have the correct semantics. These scores should therefore complement, rather than replace, the structural precision, recall, and F1 measures.

## Statistical tests

`permutation_tests()` estimates the effects of model, prompting strategy, and the model × prompt interaction in the factorial design. Requirements scenario is included as a block, so the analysis accounts for the fact that each model/prompt combination is observed under every scenario. For each effect, the script fits the full and reduced design matrices, computes an observed F statistic, and permutes residuals within scenario blocks to generate a null distribution while preserving the blocked/paired structure of the experiment.

The resulting `statistical_tests.csv` contains:

- `F`: the observed effect statistic comparing the full model with a model that omits the tested effect;
- `Permutation p`: the fraction of permuted statistics at least as large as the observed statistic, with a small-sample correction of `+1` in the numerator and denominator;
- `Partial eta squared`: the proportion of explainable variation attributable to the tested effect after comparing the reduced and full residual sums of squares.

The default is 20,000 permutations:

```bash
python3 scripts/quantitative_analysis.py --permutations 20000
```

Permutations approximate the effect's null distribution without relying on a large-sample parametric approximation. A larger number makes the estimated p-value less dependent on random resampling and provides finer p-value resolution; 20,000 is a practical reproducible default, using the script's fixed random seed. Fewer permutations can be useful for quick checks, while final analyses should use the default or a larger value.

Because there are only three scenario-level observations for each model/prompt combination, inferential results should be interpreted as exploratory. The permutation procedure improves alignment with the blocked design, but it cannot compensate for the limited number of independent experimental units.

## Outputs

Results are written to `results_quantitative/`:

- `checklist_scores.csv` and `checklist_item_outcomes.csv`: checklist-level and criterion-level data.
- `reference_metrics.csv`: automatic comparison metrics for every model/prompt/scenario combination.
- `table_cqs_by_model_prompt.csv` and `table_reference_metrics.csv`: aggregated tables.
- `statistical_tests.csv`: blocked factorial permutation tests for model, prompt, and their interaction.
- `planned_contrasts.csv`: descriptive paired contrasts.
- `analysis_report.md`: compact report with tables and interpretation.
- `figures/cqs_dimensions_heatmap.png` and `latex/*.tex`: publication-oriented artifacts.
- `metadata_audit.csv` and `analysis_manifest.json`: reproducibility and metadata checks.
