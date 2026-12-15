# LSR Explorer

Single-page app for NWS Local Storm Reports (data: Iowa Environmental Mesonet archive).
Pick a state and period, collapse repeat reports per place + county + event type, filter/sort,
then export CSV (simple or navigated with lat/lon) or templated plain text.

Static site: serve `index.html` from any static host (e.g. GitHub Pages) or open it locally.
It must be served from a host that allows requests to mesonet.agron.iastate.edu.

Parked: cleaning up locations like "5 NW Columbus".
