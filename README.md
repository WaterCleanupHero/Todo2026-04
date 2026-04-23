# Bonapartedok cleanup map

This repository contains a static interactive map for surveyed submerged objects in Bonapartedok.

## What's included

- `index.html` — the interactive map app
- `points.geojson` — the map data
- no build step required

## Publish on GitHub Pages

1. Create a new GitHub repository.
2. Upload all files from this folder to the repository root.
3. In **Settings → Pages**:
   - under **Build and deployment**
   - choose **Deploy from a branch**
   - select your main branch
   - select the **root** folder (`/`)
4. Save. GitHub Pages will publish the site.

## Edit the data

Open `points.geojson` and update the feature properties or coordinates.
If you want, you can later replace the data file with a new export from Excel.

## Current dataset

- Total objects: 25
- Types: Balk/Buis: 7, Frame: 8, GZO: 10
- Priority buckets: low: 5, high: 1, medium: 19
