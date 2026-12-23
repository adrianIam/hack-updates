# Cyber incident catalogue

An Australia-first index of publicly reported cyber incidents, grouped by related event and ordered by most recent material update. International entries are included when especially significant. The catalogue is curated, not exhaustive, and is not an official register.

## View the catalogue

The site is a static single page and needs no build tools, packages, account keys or backend.

- GitHub Pages: enable **Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save**. Once deployment finishes the project URL is https://adrianiam.github.io/hack-updates/.
- Local preview: download or clone this repository and run `python3 -m http.server 8000` from its root. Open http://localhost:8000/. Opening index.html directly as a local file may prevent JSON loading because of browser file restrictions.
- Search across organisations, summaries, affected information, location and history; combine filters by location, sector, incident type, status and information affected. Latest-update-first is default; first-known-report and alphabetic sorting are available.
- Download the current raw dataset using the link on the page.

## Updates and evidence

`incidents.json` is the only file that needs regular data updates. It contains a UTC `updatedAt` and an `incidents` array. Each item has a stable `id`, `organisation`, `country`, `sector`, `type`, `status`, `firstReported`, `lastUpdated`, `summary`, `affected`, `tags`, `sources` and `updates`. Sources are objects with `title` and public `url`; updates contain a date, text and sources. Dates represent public report or update dates captured in the catalogue, not the incident's occurrence date. Do not mistake record counts for numbers of people.

Keep existing IDs and historical updates. Append a dated update for material changes, merge related supplier incidents, don't conflate precautionary outages with confirmed breaches, and never publish personal records, leaked material or operational attack instructions. Prioritise official notices and credible news; state uncertainty where reporting is incomplete. Sort by latest update and then first reported date descending before saving. The page also sorts at render time and fetches the current JSON without cache.
