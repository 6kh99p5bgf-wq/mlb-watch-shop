# Shop refresh

`refresh_mlb_shop.py` builds `mlb-shop.json` (team gear shown in the game panel) from the Impact catalog.
`.github/workflows/shop.yml` runs it daily, saves the list in `docs/` and publishes it with GitHub Pages.

One-time setup, in this repo on github.com:

1. Settings, Secrets and variables, Actions: add `IMPACT_ACCOUNT_SID` and `IMPACT_AUTH_TOKEN`
   (Impact: Account Settings, API). Never commit them.
2. Settings, Pages: set Source to "GitHub Actions".
3. Actions, "Refresh shop feed", Run workflow.

The app reads `https://6kh99p5bgf-wq.github.io/mlb-watch-shop/mlb-shop.json`. Until that file exists,
the panel shows only the two "Shop all" buttons.

Test without the network: `python3 refresh_mlb_shop.py --sample FILE --out test.json`
