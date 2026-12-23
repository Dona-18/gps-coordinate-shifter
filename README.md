# GPS Shift & Plot

Interactive WGS84 geodesic coordinate plotter, villa/subdivision plan box editor, and commercial POI scanner — single-file web app (`index.html`).

## Live Site

Hosted via GitHub Pages: https://dona-18.github.io/gps-coordinate-shifter/

## Key Features

- **Plot & shift coordinates:** Paste `lat, long` rows, duplicate/shift by geodesic distance & heading, straighten, combine, and organize into categories.
- **Draw & size boxes:** Draw lines/polygons, generate exact-area geodesic boxes by hectares (`ha`), and edit corners on the map.
- **Image → Boxes editor:** Load a site plan image, auto-extract or manually draw/continue plot shapes and lines, align to satellite imagery, and add to map.
- **Commercial POI scanner:** Scan commercial & public POIs inside drawn boxes using your own client-side Google Places API key (stored only in your browser's `localStorage`).
- **Export:** KML, Excel (`.xlsx`), GeoJSON, and clipboard coordinate formats.

## Run Locally

Open `index.html` directly or serve locally:

```bash
python3 -m http.server 8080
```
