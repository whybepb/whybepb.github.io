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
src/pages/index.astro     the page (projects list lives at the top)
src/pages/404.astro       not-found page
src/layouts/Layout.astro  <head>, meta tags, structured data
src/data/links.ts         contact links (header, footer, structured data)
src/styles/global.css     colour tokens, light + dark
public/                   favicon, og.png, robots.txt
```

## Design

Paper `#FBFAF8`, ink `#1B1A17`, red-lead accent `#D9481F`. IBM Plex Sans + IBM Plex Mono.
The Pb tile is element 82, lead: my initials and the handle `whybepb`.
