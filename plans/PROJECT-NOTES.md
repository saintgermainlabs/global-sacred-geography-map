# Vibras Sagradas sacred-geography map — project notes (ON HOLD)

Status: **on hold since 2026-12-10.** Planning is finished, but no code has been written. The ready-to-run plan is [`2026-12-10_backbone-leyline-grids.md`](2026-12-10_backbone-leyline-grids.md) (6 steps, reviewed by 4 passes). To resume: read this file, re-check the open items below, then run `/implement-plan plans/2026-12-10_backbone-leyline-grids.md`.

Nothing in the repo has changed except this `plans/` folder, which is not yet committed.

## 1. Vision

Vibras Sagradas wants three maps built on one reusable backbone:

1. **Sacred-geography globe** (first). Ley lines, the 7 earth chakras, sacred and mystical sites (e.g. Kailasa temple), and later intentional communities.
2. **Practitioner/therapist finder.**
3. **Astrocartography map.**

Every feature is a **plugin**, so the backbone can be reused across the three maps.

## 2. What this repo is (facts found)

- **It is a TerriaJS monorepo** (Cesium 3D globe, with a Leaflet 2D fallback) that the user forked from **leylines.ch by Joerg Roth**. The only remote is `origin`, the user's GitHub copy. All Leylines-specific commits are by Joerg Roth. The latest is a merge of `upstream/main` on 2026-11-20.
- **Leylines customisations:**
  - The custom Express `/api` in `packages/terriajs-server/lib/api.js` reads an external PostGIS database through a schema allowlist (`sacredsites`, `megalithic`, `unesco`, `leylines`, …) and returns CZML/KML.
  - It is wired into the server at `makeserver.js` around line 52.
  - Helper files: `leylines.js`, `postGIS.js`, `createCzml.js`, `createGeometry.js`, `createKml.js`.
- **The data is not in the repo.** `../leylines-config` and `../leylines-geodata` don't exist. `scripts/sync-leylines-db.sh` copies Joerg's database with `pg_dump`. There are no migrations or seed files.
- **Grid catalogs:**
  - `apps/terriamap/wwwroot/init/leylines.json` holds about 490 items.
  - `wwwroot/catalogs/catalog-{uvg,pole,experimental}Grids.json` hold about 2,000 grid items in total: UVG, platonic, Archimedean and Catalan solids and `dualGeodesic`, anchored at Giza, Kailash, the poles, Delphi and other places. They are all dynamic `api/createGrid/...` CZML links.
- **The grid maths lives in `leylines-solids`** (`github:leylines/leylines-solids`, pinned to commit 926b079). It has **no license** (the GitHub API reports `license: null`), which makes it all-rights-reserved, so we may not reuse it.
- **How the existing grids work:**
  - The grid generation itself needs no database.
  - Each grid also searches POIs in PostGIS unless the URL ends in `/off`.
  - Edges are not densified. They follow the globe only because of `followSurface` and KML `tessellate`.
- **`apps/terriamap/lib/Plugins/UvgGridFunction.ts`** calls the server, not computing anything in the browser, and is never registered.
- **Plugin system:**
  - `apps/terriamap/plugins.ts` (currently empty) is loaded by `lib/Core/loadPlugins.ts` through `terriajs-plugin-api` 0.0.1-alpha.17.
  - Custom catalog types can also be registered with `CatalogMemberFactory.register`.
- **Infrastructure:**
  - Compose services: `db` (postgis 17-3.6), `leylinesmap` (4 replicas), `geoserver`.
  - Production uses Traefik with ACME and images published to `ghcr.io/leylines`.
  - There are no user accounts.
  - i18n is turned off (en and fr configured); TerriaJS ships an `es` translation.
- **Leylines' license is unclear.** The repo license is TerriaJS's Apache-2.0. The leylines files carry no license headers.
- **Gotchas:**
  - `make clean-dev` fails when `wwwroot/leylines-geodata` is a real directory, not a symlink.
  - `.gitignore` ignores `.env.*` except `.env.example`.

## 3. Decisions made (grilling session, 2026-12-10)

| # | Decision |
|---|---|
| Base | TerriaJS for the sacred and astrocartography maps. The practitioner finder may share only the data and API layer (still open). |
| Backbone | One monorepo with shared `packages/`. Each map is a config-only **profile** (`apps/<map>/`) built by the shared `apps/terriamap` shell, so separate deploys are still possible. All maps use one shared PostGIS server. |
| Plugin | A package containing a catalog fragment, SQL migrations and a seed (static or generated), an optional server router mounted at `/api/p/<name>`, and optional client code. |
| Data | PostGIS is the source of truth. dbmate handles migrations. Data reaches the map as GeoJSON over the existing Express `/api`. No GeoServer for new layers. |
| Editing | Only the team in V1. Public submissions with moderation come later (practitioner finder). |
| Languages | English and Spanish. |
| Accounts | None in V1. Later, the Vibras shared Supabase SSO (see the second brain, `infrastructure/authentication/2026-10-27-vibras-shared-login.md`). |
| Hosting | Coolify behind a Cloudflare tunnel, on a subdomain of vibras-sagradas.com. This needs a separate deploy plan. |
| Fork | Vibras work goes in new packages and files. Upstream TerriaJS and leylines files change only through small, documented hooks. |
| leylines data | The agreement with Joerg is **unsure**, so nothing may depend on his database, his config or `leylines-solids`. |
| **V1 scope** | **Ley lines only, as geometric global grids:** the Becker-Hagens UVG grid (points and lines) plus the 5 platonic solids. Precomputed into PostGIS, our own TypeScript geometry, one fixed orientation. |
| Platonic solids | Inscribed in the UVG frame: icosahedron on the UVG icosahedron points, dodecahedron on the face centres, octahedron on 3 perpendicular edge-midpoint axes, cube and tetrahedron on dodecahedron vertices. |
| UVG numbering | Popups show the published Becker-Hagens numbers 1–62. |
| Deferred | Computed alignments between sites, traced historical leys (Watkins, Michael/Mary), adjustable orientation, Archimedean and Catalan grids, earth chakras (Shasta, Titicaca, Uluru, Glastonbury, Giza, Kailash, Haleakalā), sacred sites, per-site SEO pages, deploy, the other two maps. |

## 4. Ley-line knowledge collected

- **There is no official ley-line dataset.** There are two families:
  - **Geometric grids**: maths only, no data needed.
  - **Alignments**: sites lying on one great circle within a tolerance.
  - Keep them as separate, clearly labelled layers.
- **The UVG grid (verified)** is a disdyakis triacontahedron on the sphere:
  - **62 points**: 12 icosahedron vertices, 20 face centres and 30 edge midpoints.
  - **180 arcs** and 120 triangles.
  - Orientation:
    - An icosahedron vertex sits on each pole (published points 61 and 62).
    - Point 1 is an edge midpoint at 31.72 N / 31.2 E.
    - In `orient` terms: anchor `26.56505117707799, 67.2`, bearing 0 (vertex 0 = published point 12).
  - **No point sits on the Great Pyramid.** It only fixes the 31.2°E meridian; point 1 is about 193 km north of it, offshore.
  - Sources:
    - https://vortexmaps.com/grid-points.shtml (published table, © 1984 EarthStar Globe, Becker & Hagens).
    - https://vortexmaps.com/bethe-hagens/bethe-hagens-planetary-grid-new-synthesis.php ("The Planetary Grid: A New Synthesis", 1984).
    - VortexMaps is the EarthStar distributor, not the authors.
  - The due-diligence check found all 62 computed points match the published table to within 0.005°.
- **Edge angles of the platonic solids:** tetrahedron 109.4712°, cube 70.5288°, octahedron 90°, icosahedron 63.4349°, dodecahedron 41.8103°.
- **Geometry rules:**
  - Use unit vectors and slerp.
  - Densify lines (about every 0.5°) so they curve correctly in every projection.
  - Split lines at ±180° and add the crossing point to both parts.
  - For alignments, a point's distance from a great circle is `asin(|n·p|)`, where n is the normalised cross product of the two endpoints.
- **Alignment data sources (for later), with their licences:**
  - **Wikidata** (CC0): preferred.
  - **OSM via Overpass** (ODbL): attribution required, and derived databases must be shared under the same licence.
  - **Megalithic Portal**: copyrighted, so don't use it.
  - Still to check:
    - Zenodo "Ley Lines, Tested" (50,822 sites, UK).
    - `data-poems/strange-places` (354k records).
    - The Kaggle Amazon archaeological sites.
- **Alignment method (for later):**
  - Search pairs of sites within a length limit.
  - Count the sites inside a corridor.
  - Keep the longest span for each set of hits.
  - Record the corridor and site count on every line.
  - A Monte Carlo baseline against random points can show how many lines appear by chance; whether to show it is a branding decision.

## 5. Open items when resuming

1. **Data agreement:** confirm with Joerg Roth whether we may use his data or code, and the licence of `leylines-solids`.
2. **Unanswered:** should the plugin package get ESLint? The plan assumes yes.
3. **Unanswered:** commit `plans/` to git.
4. **Expected issue:** TerriaJS probably can't translate catalog item names, so names fall back to bilingual text such as "Ley Lines · Líneas Ley".
5. **Risks:**
   - The seed generator uses `import.meta.main`, which Node 24 marks as early development.
   - The plugin's `./geometry` export points to a `.ts` file, which Node refuses inside `node_modules` after `pnpm deploy`. That matters for the later in-browser adjustable grid.
6. **Before step 2:** re-fetch the 62-point table from vortexmaps.com.
7. **Step 6 prerequisites:** Docker and a local `.env` built from `.env.local.example`. Its database URL needs `?sslmode=disable`.
