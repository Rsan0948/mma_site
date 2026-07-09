# mma_site

The public home of my MMA predictions — a static page (Vercel) that renders
`data/predictions.json`.

## Data flow

Predictions are generated and reconciled by the
[mma_fight_analysis](https://github.com/Rsan0948/mma_fight_analysis) engine.
To refresh this site after an event:

```bash
# in the engine repo
python3 scripts/staging_workflow.py --max-events 20   # scrape new results (safe staging path)
python3 scripts/reconcile_results.py                  # fill win/loss on stored predictions
python3 scripts/export_site_predictions.py --out ../mma_site/data/predictions.json

# in this repo
git add data/predictions.json && git commit -m "Update predictions" && git push
```

Result values: `win` / `loss` (counted in the record), `nc` (draw, no-contest,
or scratched bout — excluded), `null` (pending). Predictions are locked before
event start; no retroactive edits.
