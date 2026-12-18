# OMS monthly compression dashboard

Single-page dashboard for feeder outage analysis (PGVCL). Everything lives in `index.html`:
data, styles and scripts. It needs no build step and no server.

## Features
- KPIs, day-wise chart, date-wise heatmap, chronic feeders, long sustain faults (> 2 h)
- Filters: circle, division, subdivision, category, date range, minimum events per feeder
- "Update data": upload a new OMS outage Excel/CSV directly in the browser
- Section order can be changed with the arrows and is remembered in the browser

## Run locally
Open `index.html` in a browser. Charts and Excel parsing load from cdnjs, so an internet connection is needed.

## Publish with GitHub Pages
1. Push this folder to a GitHub repository.
2. In the repository open Settings > Pages.
3. Under Build and deployment choose "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Save. The site appears at `https://<your-user>.github.io/<repo-name>/` after a minute.

## Notes
- `index.html` is about 8 MB because the feeder data is embedded. GitHub accepts files up to 100 MB.
- The page contains operational outage data. Use a **private** repository unless the data may be public.
