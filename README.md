# OMS monthly compression

Static PGVCL dashboards (single HTML files, no build step).

- `index.html` - OMS monthly compression (November), feeder outages vs feeder master. Supports uploading a newer OMS Outages-List Excel/CSV in the browser.
- `feeder-fault-19-nov.html` - feeders in fault vs feeder master (19 Nov).
- `daily-outage-18-nov.html` - daily feeders with outages over 30 min (18 Nov).
- `scripts/` - Python helpers used to build the embedded data and theme. The raw Excel exports and the feeder master are not stored here.
