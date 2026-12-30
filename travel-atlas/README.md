# POV of Vamsi — Travel Atlas

A responsive, static personal travel and content tracker. The existing photography portfolio is unchanged.

## Start
Open index.html via a static HTTP server, or deploy this directory on GitHub Pages / Cloudflare Pages. No build step or credentials are required. For Cloudflare Pages, use Framework preset None and build output directory travel-atlas.

## Geographic data
- Leaflet renders a neutral vector map without third-party political basemap tiles. The official India layer is drawn on its own higher pane so conflicting borders do not show through.
- India's national outline comes from Survey of India's published [Outline of India international boundary](https://surveyofindia.gov.in/pages/outline-maps-of-india) ([original RAR](https://surveyofindia.gov.in/documents/Outline_of_India.rar)). Source shapefile DBF date: 2026-11-17. Reprojected from its Lambert conformal conic CRS to WGS84 and topology-preserving generalised at 1,000 metres for world-scale browser display; all 1,151 polygon components retained. The published source allows non-commercial website use; see [Survey of India coverage and terms](https://www.surveyofindia.gov.in/documents/ibd-vectorformat.pdf). © Survey of India. This layer is versioned locally and must be refreshed from the official publication when a new release is available.\n- Other country/territory outlines are fetched at runtime from geo-countries (Natural Earth-derived), excluding its India feature. They follow that dataset's conventions. The official India polygon is painted above them, and no political basemap tiles are loaded. The map intentionally has no street/road detail; live destination search still uses OpenStreetMap.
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
