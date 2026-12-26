# POV of Vamsi

Photography portfolio and Travel Atlas hosted together on Cloudflare Pages.

- Website: https://pov-vamsi-travel-atlas.pages.dev/
- Travel Atlas: https://pov-vamsi-travel-atlas.pages.dev/atlas/
- Gallery: /#gallery
- Production source: main branch, repository root, no build command.
- Legacy GitHub Pages visitors are redirected to Cloudflare, preserving query/fragment.

## Data and privacy

The atlas retains the same Cloudflare origin and localStorage key as its earlier standalone deployment, so existing browser records remain on the same device. The homepage map is a preview; selecting a country opens the full atlas. Cross-device sync and authenticated dashboard are not yet implemented.

See [atlas documentation](atlas/README.md) for geographic sources, including the official Survey of India outline, and usage restrictions.
