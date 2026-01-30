# Manifest
## Included

- `README_peer_review.md`, `MANIFEST_peer_review.md`, `requirements.txt`, `config.yaml`
- `src/config.py`, `src/pipeline.py`, `src/__init__.py`
- `src/analysis/` taxonomy analysis modules
- `src/viz/` taxonomy visualization modules (`taxonomy_maps.py`, `taxonomy_figures.py`, `maps.py`, optional `clade_figures.py`)

## Not included

- Data files of any kind.
- Preprocessing and download pipelines.
- Full-paper figure orchestration scripts.

## Entry point

```bash
python -m src.pipeline taxonomy-info --config config.yaml
```
