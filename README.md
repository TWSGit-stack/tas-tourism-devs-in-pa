# Tourism developments in Tasmania's national parks and reserves

An interactive Leaflet map of the 17 live tourism proposals accepted through the Tasmanian Government's tourism expression of interest process for national parks and reserves, with the option to only show the ones in the TWWWHA.

## Files

- `index.html`: the map page (Leaflet 1.9.4 from cdnjs, no build step)
- `data/projects.geojson`: the project points (WGS84). Edit this file to move dots or change details.
- `data/twwha.json`: the TWWHA boundary, from the Australian Government World Heritage Areas dataset, simplified to about 100 m

## Publish on GitHub Pages

1. Create a new repository and upload all the files, keeping the `data` folder.
2. In the repository, go to **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, select `main` and `/ (root)`, then save.
4. After a minute or two the map is live at `https://<account>.github.io/<repo>/`.

GitHub Pages sites are public, even when the repository is private (unless your organisation is on GitHub Enterprise). Don't add anything that shouldn't be public.

## Editing project locations

Locations come from the Tasmanian Government EOI proposal locations layer. To change them:

1. Open `data/projects.geojson` in QGIS or ArcGIS Pro.
2. Move the points, then save as GeoJSON in EPSG:4326 and keep the same attribute names: `name`, `stage`, `twwha`, `status`, `location`, `proponent`, `brief`, `description`.
3. Upload the file again, replacing the old one.

Use the `stage` values `Concept accepted`, `Approvals` or `Operating`, and the `twwha` values `Inside TWWHA` or `Outside TWWHA`, so the colours and filters still work.

## Basemaps

The layer switcher at the top right offers LIST Topographic, Esri Topographic (the default), Esri Imagery and OpenStreetMap. The LIST tile address hasn't been tested yet. If that layer stays blank, check the current LIST basemap service URL and update it in `index.html`.

## Source

Coordinator-General, Tourism EOI accepted concepts: https://www.cg.tas.gov.au/investment_opportunities/tourism_eoi_process/accepted_concepts (page last reviewed 1 September 2026; compiled 14 December 2026).
