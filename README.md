# whybepb.site

Personal site of Prathmesh Bhardwaj. Built with [Astro](https://astro.build) and
Tailwind CSS v4. GitHub Pages deploys from `main` via `.github/workflows/deploy.yml`.

## Develop

```sh
npm ci
npm run dev      # http://localhost:4321
npm run build    # static output in dist/
```

## Design

Pb is my initials and the symbol for lead, element 82. The orange stamp, warm
paper and ink palette carry through to the pixel art. Astro self-hosts Geist at
build time. The theme follows the system color scheme.

The project links and native disclosures work without JavaScript. Small scripts
add the Bangalore clock, copy button and interactive screen. Select the computer
to change its display or focus a project to preview it. Motion is optional.
Expanding a project updates the URL so you can share a direct link to it.
The small [JioHotstar site icon](https://secure-media.hotstar.com/web-assets/prod/jv-jhs_favicon.ico)
is stored locally as `public/jiohotstar.png` (the original 64 px PNG).

## Layout

```
src/pages/index.astro              introduction, projects and benchmark data
src/pages/404.astro                not-found page
src/components/ElementTile.astro   Pb periodic-table cell
src/components/Desk.astro          inline SVG computer and display controls
src/components/ProjectIcon.astro   pixel icons keyed by project ID
src/layouts/Layout.astro           metadata, structured data and font
src/data/links.ts                  email and profile links
src/styles/global.css              colour tokens, typography and layout
public/                            favicon, sharing preview and robots.txt
```
