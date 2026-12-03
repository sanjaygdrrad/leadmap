# LeadMap

Find businesses **without a website** within a radius of any point, using OpenStreetMap data.
Runs entirely in the browser: no installation, no server, no API keys.

## Features
- Pick a centre by place search, "use my location", typing coordinates, or clicking/dragging on the map
- Radius from 100 m to 7 km (searches over 5 km can take 1–2 minutes)
- Business types: shops, food & drink, hotels & lodging, health, fitness, offices, workshops, training
- Each business is classified as **No website**, **Social only** (Facebook/Instagram etc.) or **Has website**
- Filter by name/type or "has phone"; a "Check on Google" link on every result to double-check it
- CSV export (UTF-8 with BOM, so Nepali names open correctly in Excel)
- Shareable searches: the URL keeps `#lat,lon,radius`

## Run locally
Open `index.html` in a browser. That's it.

## Deploy free on GitHub Pages
1. Push this folder to a GitHub repo.
2. Repo **Settings → Pages → Source: Deploy from a branch → `main` / root**.
3. Your app is live at `https://<user>.github.io/<repo>/`.

## How it works
- Business data: [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) (OpenStreetMap), queried with `around:radius,lat,lon`
- Place search: [Nominatim](https://nominatim.org/)
- Map: [Leaflet](https://leafletjs.com/) with OpenStreetMap tiles

All three are free community services with fair-use policies. Keep searches reasonable, and move to
your own Overpass instance or a tile provider if traffic grows.

## Limitations
- "No website" means none is recorded in OpenStreetMap. Always verify (use the "Check on Google" link).
- OSM coverage varies by area. You can help by adding missing businesses at openstreetmap.org.

## Licence
Code: MIT. Data: © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright).
