# POV of Vamsi — Travel Atlas

A responsive, static personal travel and content tracker. The existing photography portfolio is unchanged.

## Start
Open index.html via a static HTTP server, or deploy this directory on GitHub Pages / Cloudflare Pages. No build step or credentials are required. For Cloudflare Pages, use Framework preset None and build output directory travel-atlas.

## Geographic data
- Leaflet renders OpenStreetMap tiles from the official tile service, with attribution.
- Country/territory outlines are fetched at runtime from the geo-countries dataset (Natural Earth-derived). Boundaries follow the dataset's conventions and update only when the upstream changes; no representation is a political statement. Small territories may be absent from the overlay.
- Destination list contains 249 ISO 3166-1 country and territory codes (not 249 sovereign countries). The coverage denominator is explicit and fixed; marking a city visited does not silently mark its country visited.
- Explicit Find requests search OpenStreetMap Nominatim; no autocomplete or bulk requests. Respect provider usage policies; for significant traffic use a dedicated geocoding/map service.
- Internet access is required for the map and live search. Manual country tracking works even if external services are unavailable.

## Data and privacy
Travel status, content stage, date, notes and links are stored in localStorage, not in the public repository. Export JSON before clearing browser data; import merges entries by identifier. This release does not sync across devices or automatically detect travel. It intentionally starts with no visits.

## Roadmap
1. Verify social profile URLs and the Shot by Vamsi website.
2. Cloudflare Pages deployment and custom domain.
3. Private, authenticated D1 storage with device sync and migrations.
4. Optional curated collections (heritage sites, parks, UK regions) with explicit denominators and source refreshes.
5. Public read-only view with opt-in sharing and private notes kept separate.
6. Photo metadata import and location suggestions, with user review before marking visits.
7. Automated browser tests and monitoring.

Social links: POV Instagram and existing photography portfolio are known; YouTube and Shot by Vamsi Instagram handles need confirmation before treating them as verified.
