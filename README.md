# OMS monthly compression dashboard

Everything sits in one folder:

| File | What it is |
|---|---|
| `index.html` | Main page: all feeders with TT, SF, ESD, PSD and Total events and outage hours (search, circle, division, subdivision, calendar dates, sort by highest events or hours, Excel download) |
| `dashboard.html` | Secondary page: KPIs, feeder tables, chronic feeders, long sustain faults (not linked from the main page) |
| `oms_outages.xlsx` or `oms_outages.csv` | **Your daily data file.** Put it in this same folder (not included in the zip). |
| `feeder_master.csv` or `.xlsx` | Optional feeder master. Not included; see `feeder_master_EXAMPLE.csv`. |

## Data input (the upload box is hidden)
Both pages read the data files from the same folder as the pages, every time they open (or when "Reload data" is pressed).

- `oms_outages.xlsx` / `oms_outages.csv`: the OMS outage export. **Replace it every day, keeping the name.** Without it, the pages show the built-in November data.
- `feeder_master.csv` / `feeder_master.xlsx`: Feeder Code, Feeder Name, Circle, Division, Subdivision, Substation, Category. Optional; without it the built-in master is used. If you add it, add the outage file too.
- `feeder_master_EXAMPLE.csv` is the built-in master in the right layout (rename to `feeder_master.csv` to use it). `oms_outages_TEMPLATE.csv` shows the outage column layout; do not use it as data.
- If both `.xlsx` and `.csv` exist, the `.xlsx` is used.

The headings follow the file: month and year, "Outages 1-23 <month>", and the file's last-updated time.

### Daily routine (GitHub)
Open the repository > Add file > Upload files > choose the new `oms_outages.xlsx` > Commit. Then refresh the page.

### Notes
- Reading the data files needs a web server (GitHub Pages works). Opened straight from disk, the pages show the built-in data instead.
- Outage columns: TND Code, Occur Date, Occur Time, Duration, Outage Type (plus Feeder Name, DISCOM Circle, Category). Dates: Excel dates, dd-mm-yyyy or yyyy-mm-dd. Duration: Excel time or hh:mm:ss.
- Large exports take about a minute to read. GitHub web upload accepts files up to 25 MB; use `git push` for larger ones (limit 100 MB).
- Counted categories: Sustain Fault (>=30 and <30 min), Transient Trappings (TT), Emergency Shutdown (incl. Unclassified), Planned Shutdown.
- Each page is about 8 MB because the built-in data is included. The data is operational: use a private repository unless it may be public.

## Publish with GitHub Pages
Push the folder, then Settings > Pages > Deploy from a branch > `main` / root. Main page: `https://<user>.github.io/<repo>/`, dashboard: `.../dashboard.html`.
