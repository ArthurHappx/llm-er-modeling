# Analysis scripts

This directory contains two complementary analysis pipelines.

## `analyze_checklists.py`

This is an extensible checklist-analysis framework. It parses standardized Markdown checklists under `analysis/` and supports exploratory summaries by model, prompting strategy, scenario, section, and criterion. It is focused on manually annotated quality judgments and can be reused or extended for other checklist-based applications.

```bash
python3 scripts/analyze_checklists.py
```

Outputs are written to `results/`. See [`analyze_checklists.md`](analyze_checklists.md) for the input format and options.

## `quantitative_analysis.py`

This is the study-specific pipeline. In addition to the manual checklist scores, it compares generated schemas with the gold-standard model, computes structural and lexical metrics, summarizes model/prompt performance, and runs exploratory statistical tests.

```bash
python3 scripts/quantitative_analysis.py
```

Outputs are written to `results_quantitative/`. Its inputs and fixed experimental assumptions are described in [`quantitative_analysis.md`](quantitative_analysis.md).
