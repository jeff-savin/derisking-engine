# Clinical Milestone De-Risking Engine

An agentic biotech intelligence workflow for identifying companies that are becoming more or less de-risked based on public clinical-trial and regulatory signals.

## MVP Scope

- Therapeutic area: `oncology`
- Universe: `20-30` public biotech / small-cap companies
- Primary source: `ClinicalTrials.gov`
- Optional enrichment: `openFDA`
- Primary user flow: rank companies by recent de-risking momentum

## First Milestone

Build a clean pipeline that:

1. loads a small oncology company universe
2. fetches relevant `ClinicalTrials.gov` studies
3. normalizes key fields
4. writes a flat table for scoring and review

## Repository Layout

- `src/config.py`: project paths and runtime defaults
- `src/fetch_trials.py`: ClinicalTrials.gov ingestion
- `src/normalize_trials.py`: flatten and clean fetched studies
- `data/company_universe/`: curated target companies
- `outputs/`: generated JSON / CSV artifacts

## Local Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m src.fetch_trials
python -m src.normalize_trials
python -m src.review_trials
python -m src.filter_trials
python -m src.signal_trials
python -m src.score_trials
python -m src.explain_scores
```

## Notes

- Keep the project narrow and explainable for the hackathon.
- Do not frame the score as approval prediction or investment advice.
- The Zerve workflow should mirror the same block-by-block pipeline.
