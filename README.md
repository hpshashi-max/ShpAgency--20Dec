# AgencyOS — Vercel deployment

Static HTML app; no framework or build step is required.

## Deploy
1. Extract this ZIP.
2. Import the folder's Git repository into Vercel, or run `npx vercel` from this folder.
3. If prompted, choose Framework Preset `Other`, leave Build Command empty, and set Output Directory to `.`.

## Data storage note
This version uses browser localStorage. Records are specific to each browser/device and are not shared between team members. Google Sheets sync and shared multi-user storage are not connected. Chart.js and Lucide load from CDNs and need internet access.
