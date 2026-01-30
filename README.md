# Taxonomy Code Package

This package is provided for taxonomy-focused analysis and visualization code. It is anonymized and intended for static code review.

## Scope

Included:
- Taxonomy analysis modules (composition, taxonomic distinctness, beta diversity, bioregionalization, clade drivers, indicator thresholds; optional clade modeling).
- Taxonomy visualization scripts (maps and summary plots).
- A minimal CLI entry point to list expected inputs.

Excluded:
- Input data files.
- Data acquisition and preprocessing pipelines.
- Any external authentication or download steps.

## How to navigate

- `src/analysis/`: analysis logic.
- `src/viz/`: visualization logic.
- `src/config.py` and `config.yaml`: configuration and path contract.
- `src/pipeline.py`: peer-review CLI.

## Input contract

The analysis assumes pre-generated, gridded taxonomy tables and environmental covariates (for example, parquet or csv artifacts). The exact expected relative paths are documented by the `taxonomy-info` command.

## Usage

Run the input checklist generator (no computation):

```bash
python -m src.pipeline taxonomy-info --config config.yaml
```

This writes `reports/inputs_check.md`.


Optional: python -m src.pipeline about
