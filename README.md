# whybepb.site

Personal site of Prathmesh Bhardwaj. One page, no JavaScript shipped.

Built with [Astro](https://astro.build) and Tailwind CSS v4. Deployed to GitHub Pages by
`.github/workflows/deploy.yml` on every push to `main`.

## Develop

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # static output in dist/
```

## Layout

```
src/pages/index.astro              the page (projects list lives at the top)
src/pages/404.astro                not-found page
src/components/ElementTile.astro   the Pb periodic-table cell
src/layouts/Layout.astro           <head>, meta tags, structured data
src/data/links.ts                  email and profile links (header, structured data)
src/styles/global.css              colour tokens (light + dark), single-column layout
public/                            favicon, og.png, robots.txt
```

## Design

Colours come from lead pigments: lead-white paper `#FBFAF8`, lead-grey ink `#1F2328`,
red-lead accent `#D9481F`. One typeface, IBM Plex Sans, self-hosted at build time by
Astro's font API. The Pb tile is element 82, lead: my initials and the handle `whybepb`.
