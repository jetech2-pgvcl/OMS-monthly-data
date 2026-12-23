# OMS monthly compression dashboard

| File | What it is |
|---|---|
| `index.html` | Main page: all feeders with TT, SF, ESD, PSD and Total events and outage hours (search, circle, division, subdivision, calendar dates, sort by highest events or hours, Excel download) |
| `dashboard.html` | Secondary page: KPIs, feeder tables, chronic feeders, long sustain faults (not linked from the main page) |
| `data/` | Backend data input (see below) |

## Backend data input (the upload box is hidden)
On every open (or when "Reload data" is pressed) each page looks in the `data/` folder:

| File you put in `data/` | Purpose | Needed? |
|---|---|---|
| `oms_outages.xlsx` or `oms_outages.csv` | The OMS outage export. **Replace this file every day** (keep the name). | Optional. Without it the pages show the built-in November data. |
| `feeder_master.csv` or `feeder_master.xlsx` | Feeder master: Feeder Code, Feeder Name, Circle, Division, Subdivision, Substation, Category | Optional. Without it the built-in master is used. |

`data/feeder_master_EXAMPLE.csv` is the built-in master in the right layout (it is not loaded automatically; rename it to `feeder_master.csv` to use it). `data/oms_outages_TEMPLATE.csv` shows the outage column layout; do not use it as data.
If both `.xlsx` and `.csv` exist, the `.xlsx` is used.

The headings follow the file: month and year, "Outages 1-23 <month>", and the file's last-updated time.

### Daily routine (GitHub)
Open the `data` folder in the repository > Add file > Upload files > choose the new `oms_outages.xlsx` > Commit. Then refresh the page.

### Notes
- Reading the `data/` folder needs a web server (GitHub Pages works). Opened straight from disk, the pages show the built-in data instead.
- Outage columns: TND Code, Occur Date, Occur Time, Duration, Outage Type (plus Feeder Name, DISCOM Circle, Category). Dates: Excel dates, dd-mm-yyyy or yyyy-mm-dd. Duration: Excel time or hh:mm:ss.
- Large exports (hundreds of thousands of rows) take about a minute to read. GitHub web upload accepts files up to 25 MB; use `git push` for larger ones (limit 100 MB).
- Counted categories: Sustain Fault (>=30 and <30 min), Transient Trappings (TT), Emergency Shutdown (incl. Unclassified), Planned Shutdown.
- Each page is about 8 MB because the built-in data is included. The data is operational: use a private repository unless it may be public.

## Publish with GitHub Pages
Push the folder, then Settings > Pages > Deploy from a branch > `main` / root. Main page: `https://<user>.github.io/<repo>/`, dashboard: `.../dashboard.html`.
