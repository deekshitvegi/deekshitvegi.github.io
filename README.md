# VKT Services website

Website for VKT Services, a Secunderabad company that has supplied, installed and maintained
two-way radio and mission-critical communications equipment since 2008. The site has a
scroll-driven hero film, a 140-product catalog with search, filters, side-by-side comparison and
interactive 3D models, a solutions section, a support page, and a small admin area for the
owner to edit products and page content without touching code.

The quickest way to see what it does is to run it locally (below) and open `/products`.

## What's in it

- **Home** – full-screen hero film (light and dark variants, wide and tall crops) that scrubs with
  scroll, then the company story, solution cards and a call to action.
- **Products** – 140 products across DMR, TETRA, Ad-Hoc, MCS and PoC, body-worn cameras, and
  licence-free radios and accessories. Search by name, brand or model, filter by category and
  subcategory, tick up to four products to compare, and open any product for its specs,
  highlights, datasheet and a 3D model where one exists.
- **Solutions, Support, About, Contact** – regular content pages.
- **Site assistant** – a chat widget backed by Gemini. The product catalog and company facts are
  sent as context so it answers about what VKT actually sells.
- **Admin** (`/admin`) – add and edit products, upload images and brochures, trash and restore.
  An optional auto-fill drafts a product description and finds candidate photos; every draft is
  reviewed by a person before it is saved.
- **`/fullyeditmode`** – the page and nav content editor.
- `robots.txt` and `sitemap.xml` are generated routes.

## Stack

- [TanStack Start](https://tanstack.com/start) and TanStack Router (file-based routes in `src/routes`)
- React 19, TypeScript, Vite 7
- Tailwind CSS 4, Radix UI primitives, GSAP for scroll animation
- `three` and `@google/model-viewer` for the 3D product viewer
- Built for Cloudflare Workers (`wrangler.jsonc`), runs as a normal Vite dev server locally
- Bun as the package manager

## Run it locally

You need [Bun](https://bun.sh) 1.x.

```bash
bun install
cp .env.example .env.local   # then fill in what you need, see below
bun run dev
```

The site is then at <http://localhost:5173>. Nothing in `.env.local` is required just to browse
the site; the catalog, 3D viewer and compare flow all work without it.

### Environment variables

| Variable | Needed for |
| --- | --- |
| `GEMINI_API_KEY` | The chat assistant and admin auto-fill. Without it the widget shows a polite "not available" message. |
| `GEMINI_MODEL` | Optional. Defaults to `gemini-2.5-flash`. |
| `ADMIN_PASSWORD` | Logging in to `/admin`. Must be at least 8 characters. |
| `EDITOR_PASSWORD` | Logging in to the content editor. At least 8 characters. |
| `GOOGLE_CSE_KEY`, `GOOGLE_CSE_ID` | Optional. Image search inside the admin auto-fill. |

For local development only, `EDITOR_DEV_NO_AUTH=true` skips the editor login. It is compiled out
of production builds. On Cloudflare, set the real values as Worker secrets instead of a file.

## Scripts

| Command | What it does |
| --- | --- |
| `bun run dev` | Vite dev server |
| `bun run build` | Typecheck, then production build into `dist/` |
| `bun run preview` | Serve the production build |
| `bun run typecheck` | `tsc --noEmit` |
| `bun run lint` | ESLint |
| `bun run format` | Prettier |
| `bun run qa:fill` | Scan for leftover template placeholder text (add `-- --strict` to fail on any) |

## Project layout

```
src/
  routes/        pages and API handlers (file-based routing)
  components/    vkt/ holds the site components, ui/ the shared primitives
  data/          product data: generated base, sourced specs, generic copy, overrides
  lib/           server helpers: admin auth, site store, chat proxy, security headers
data/            site.json (nav and page content) and admin-products.json (admin edits)
public/
  assets/        hero films and stills, product images, 3D models (.glb), solution photos
  brochures/     manufacturer datasheets, plus researched/ for the rest of the catalog
scripts/         catalog and asset tooling, see below
packages/        small local workspace packages the app imports
migrations/      D1 schema (unused unless the manifest turns the database on)
```

### How the catalog is built

`src/data/products.ts` merges several layers: the generated base list, datasheet-sourced specs,
generic copy for products without a datasheet, and any edits made in the admin. The helpers in
`scripts/` produce those inputs:

- `gen-products.mjs` scans a folder of product photos and writes `products.generated.ts`. It
  expects the source images in a `Two-way-Radios/Two way Radios` folder at the repo root, which is
  not committed.
- `clean-images.py` removes backgrounds so every product sits on the same tile (needs `rembg`).
- `optimize-glb.py` shrinks the 3D models by downscaling their embedded textures.
- `gen-brochures.py` and `stamp-confidence.py` build and stamp datasheet PDFs. Only stamp a PDF
  you have checked against the product.

### Adding a 3D model

Drop the `.glb` in `public/assets/products/models/`, then point the product at it with
`model3d: "/assets/products/models/<file>.glb"` in `src/data/products.ts`. Run it through
`optimize-glb.py` first if the file is large.

## Deploying

The Worker entry is built by `vite build` (`dist/server/server.js`) and static files are served
from `dist/client`. `wrangler.jsonc` is only the local build config; the deploy pipeline
generates its own. Pass secrets as Worker secrets, never in the repo.

## Notes

- The admin and editor areas log in with the passwords above. With no password set, login is
  refused.
- `routeTree.gen.ts` is generated by the router plugin. Don't edit it by hand.
