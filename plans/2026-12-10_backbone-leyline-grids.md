# Plan: Map backbone + reference plugin (ley-line grids)

## Context

Vibras Sagradas will run three maps on one TerriaJS backbone: (1) sacred-geography globe, (2) practitioner finder, (3) astrocartography. Every feature must be a removable **plugin** so the backbone is reusable. This repo is a fork of leylines.ch (Joerg Roth); the leylines PostGIS data lives in an external DB and the data agreement is **unsure**, so nothing in this plan may depend on `../leylines-config`, `../leylines-geodata`, the leylines DB, or the unlicensed `leylines-solids` package (GitHub API: `license: null`, so all rights reserved).

V1 focuses entirely on **ley lines as geometric global grids**. This plan builds the backbone and proves it end to end with one plugin: the Becker-Hagens UVG grid plus the 5 platonic solids, computed by our own TypeScript geometry, precomputed into PostGIS and served over `/api/p/leyline-grids`.

### Decisions settled in the grilling session

- TerriaJS for maps 1 and 3; practitioner finder may share only data/API (open).
- Monorepo: shared `packages/`, one map = one profile/deploy, one shared PostGIS server.
- Plugin = package bundling catalog fragment + SQL migrations/seed + optional server router + optional client code.
- PostGIS is the source of truth; dbmate for migrations; seeds are reproducible from git (static SQL or a generator command).
- Data to map: PostGIS → GeoJSON over the existing Express `/api`; no GeoServer for new layers.
- Languages: English + Spanish. No accounts in v1 (later: Vibras shared Supabase SSO).
- Vibras work lives in new packages/files; upstream TerriaJS and leylines files change only via small documented hooks.
- V1 ley lines = geometric grids only: Becker-Hagens UVG (points + lines) + tetrahedron, cube, octahedron, dodecahedron, icosahedron (lines). Clean-room geometry (no `leylines-solids`).
- Grids are precomputed and stored in PostGIS. One fixed canonical orientation per grid in V1; user-adjustable anchor/rotation is a later version reusing the same geometry module in the browser.
- 3D Cesium globe default. Domain: subdomain of vibras-sagradas.com (deploy is a later plan).
- Assumed (user has not answered yet): the plugin package gets ESLint + typecheck scripts.

### Out of scope (later plans)

Computed alignments between sites (great-circle corridor search, Wikidata data), traced historical lines (Watkins leys, Michael/Mary), Archimedean/Catalan grids, adjustable grid orientation, earth-chakras plugin, sacred-sites plugin, Wikimedia image pipeline, per-site SEO pages, Coolify/Cloudflare deploy + Docker image changes, accounts, practitioner finder, astrocartography, any import of leylines data.

## Approach

One shared build shell (`apps/terriamap`) + per-map **profile** directory (`apps/sacred-map/`, config only). A profile = Terria `config.json`, `serverconfig.json`, a base init file, and the list of enabled plugins. A build script merges enabled plugins' catalog fragments into the profile's init file. The server gets one small hook that mounts each enabled plugin's router under `/api/p/<plugin>`. Dev uses its own compose DB so the leylines stack is untouched. Dev wiring reuses the existing Makefile symlink/backup pattern (`dev-config` / `clean-dev`).

Refinement of "each map is its own app": a separate `apps/<map>` holding only config, not a second copy of the TerriaMap build (gulpfile/buildprocess). Separate deploys still work because an image is built per profile.

Node is 24.22 (`.nvmrc`), which runs `.ts` files directly via type stripping, so the plugin's geometry and seed generator are TypeScript with **erasable syntax only** (no enums, namespaces, parameter properties) and need no build step. The plugin's server router stays plain JS (it only reads PostGIS).

## Files

### New: `packages/map-plugins/leyline-grids/`

- `package.json` — name `@vibras/plugin-leyline-grids`, `"version": "0.1.0"` (read by the generator as `generator_version`), `"private": true`, `"type": "module"`, `"engines": { "node": ">=24" }` (eslint-plugin-n's `no-unsupported-features/*` rules read it; without it they assume an old Node and flag `node:test` / type stripping), `exports`: `"./server": "./server/index.js"`, `"./catalog.json": "./catalog.json"`, `"./package.json": "./package.json"` (needed so scripts can locate the package dir; without it `require.resolve(".../package.json")` throws `ERR_PACKAGE_PATH_NOT_EXPORTED`), `"./geometry": "./src/geometry/index.ts"` (for the later in-browser adjustable grid); `"vibras": { "schema": "leyline_grids", "seedCommand": "node scripts/generate-seed.ts" }` (plugin metadata read by `db-migrate.sh`: migrations table name and how to produce the seed SQL; the package name contains `-` which is not a safe unquoted SQL identifier); `"scripts": { "test": "node --test", "lint": "eslint .", "typecheck": "tsc --noEmit" }` (no `dev` script, so `turbo run dev` ignores it); deps: `"express": "catalog:runtime"`; devDeps: `"supertest": "^7.2.2"` (same as `terriajs-server`), `"@types/node": "catalog:types"` (needed by `tsc` for `node:test`, `node:assert`, `process`; same as `packages/design-system/icons`), `"typescript": "catalog:build"`, and `"typescript-eslint"`, `"@eslint/js"`, `"@eslint/json"`, `"eslint"`, `"eslint-config-prettier"`, `"eslint-plugin-n"`, `"globals"` all as `catalog:lint`.
- `eslint.config.mjs` — mirrors `packages/terriajs-server/eslint.config.mjs` (which only matches `**/*.{js,mjs}` and has no TS parser), plus a `**/*.ts` block using `typescript-eslint` (`tseslint.configs.recommended`, parser from `typescript-eslint`, as `packages/design-system/icons` does) with the same `n/*` rules; globals `globals.node` only (no jasmine: tests use `node:test`).
- `tsconfig.json` — `noEmit`, `strict`, `allowImportingTsExtensions`, `erasableSyntaxOnly`, `verbatimModuleSyntax` (Node type stripping does not elide type-only imports, so a type imported without `import type` fails at runtime; this flag makes `tsc` catch it), `resolveJsonModule` (generator imports `../package.json` with `{ type: "json" }`), `types: ["node"]`, `module`/`moduleResolution`: `nodenext`, `include`: `["src", "scripts", "spec"]`; relative imports use explicit `.ts` extensions (required by Node type stripping).
- `src/geometry/vec3.ts` — unit-vector maths: `fromLatLon`, `toLatLon`, `cross`, `dot`, `normalize`, `slerp`, `angle`, rotation matrix from axis/angle.
- `src/geometry/solids.ts` — canonical unit-sphere solids: tetrahedron (4 vertices / 6 edges), cube (8/12), octahedron (6/12), icosahedron (12/30, from the cyclic permutations of `(0, ±1, ±φ)`), dodecahedron (20/30, the normalized icosahedron face centres). Edges are derived as vertex pairs at the minimum angular distance with a 1e-9 rad tolerance; no hand-typed edge lists.
- `src/geometry/uvg.ts` — Becker-Hagens UVG built from the icosahedron as the spherical disdyakis triacontahedron: **62 points** (12 icosahedron vertices `kind: "icosa"`, 20 face centres `kind: "dodeca"`, 30 edge midpoints `kind: "edge"`) and **180 great-circle arcs** (60 half-edges of the icosahedron edges `kind: "icosa-edge"`, 60 face-centre→vertex `kind: "centre-vertex"`, 60 face-centre→edge-midpoint `kind: "centre-midpoint"`). Points carry a stable `idx`. Due diligence found a citable published UVG point numbering (points 1–62, with 61/62 = North/South Pole): https://vortexmaps.com/grid-points.shtml (© 1984 The EarthStar Globe by Bethe Hagens and Bil Becker); **decided: point `idx` = the published number 1–62.** `uvg.ts` assigns it by matching each computed point (after `orient`) to the published table, embedded as a constant `UVG_PUBLISHED_POINTS: [number, lat, lon][]` in `src/geometry/uvg-points.ts` with the source URL in a comment, within 0.01°; it throws if any point is unmatched or matched twice. Arc `idx` stays internal (0–179).
- `src/geometry/orient.ts` — `orient(points, { anchorLat, anchorLon, bearingDeg })`: the rotation that puts reference vertex 0 at the anchor and its reference neighbour on the given initial bearing from the anchor.
- `src/geometry/lines.ts` — `densify(a, b, stepDeg = 0.5)` via slerp (endpoints preserved); `toLonLatParts(points)` splitting at the antimeridian into MultiLineString parts (no part has a consecutive |Δlon| > 180; the crossing point is interpolated and appended/prepended at ±180 to both parts so no gap is left; at an exact pole the longitude is copied from the neighbouring point).
- `src/geometry/index.ts` — re-exports + `buildGrid(def)` returning `{ points: [{ idx, kind, lon, lat }], arcs: [{ idx, kind, lengthDeg, parts: number[][][] }] }`. Every function re-exported here is public API (package export `./geometry`), so each gets a JSDoc comment (CONTRIBUTING.md: public functions SHOULD have JS-doc comments): `buildGrid`, `orient`, `densify`, `toLonLatParts`, the solid/UVG builders and the `vec3` helpers.
- `src/grids.ts` — the V1 grid definitions, single source for the seed generator and tests: slugs `uvg`, `tetrahedron`, `cube`, `octahedron`, `dodecahedron`, `icosahedron`; each `{ slug, family: "uvg" | "platonic", solid, name_en, name_es, description_en, description_es, anchorLat, anchorLon, bearingDeg, color, sources: [{ title, url }] }`. Canonical UVG orientation (settled by due diligence from the published Becker-Hagens point table, https://vortexmaps.com/grid-points.shtml; all 62 published points match the disdyakis triacontahedron in this orientation to ≤ 0.005°, the table's 2-decimal rounding): an icosahedron **vertex** at each geographic pole (points 61/62); point 1, an icosahedron **edge midpoint**, at 31.72 N / 31.2 E on the Egyptian continental shelf, about 193 km north of the Great Pyramid. Becker & Hagens describe the grid as "anchored to the north and south axial poles and the Great Pyramid at Gizeh" (https://vortexmaps.com/bethe-hagens/bethe-hagens-planetary-grid-new-synthesis.php): the pyramid fixes the 31.2 E meridian, no grid point sits on the pyramid itself. In `orient` terms for `uvg`: `anchorLat: 26.56505117707799` (= atan(1/2) in degrees, published 26.57), `anchorLon: 67.2`, `bearingDeg: 0` (vertex 0 = published point 12, reference neighbour = the North Pole vertex). **Platonic solids (decided): inscribed in the UVG frame**, so every layer lines up with the UVG points. They are not oriented with their own anchor/bearing; instead `buildGrid` applies the UVG rotation to the canonical solid and the solid's vertices are chosen from UVG points: icosahedron = the 12 `icosa` points; dodecahedron = the 20 `dodeca` points; octahedron = 6 `edge` points forming 3 mutually perpendicular axes (pick the triple containing published point 1, so the choice is deterministic); cube = 8 `dodeca` points forming one of the 5 cubes inscribed in the dodecahedron (each dodecahedron vertex lies on exactly 2 of them, so: of the 2 cubes containing published point 2, take the one whose published point numbers have the lower sum); tetrahedron = the 4 alternate vertices of that cube that include published point 2 (unique once the cube is fixed). The octahedron triple through point 1 is unique (the 15 midpoint axes split into 5 perpendicular triples, each axis in exactly one). Edges are then derived by minimum angular distance as for any solid. For these grids `anchorLat/anchorLon/bearingDeg` store the UVG values for the record. Descriptions must not claim a grid point sits on the Great Pyramid. `sources` must be real, reachable URLs (check with `curl -sI`).
- `scripts/generate-seed.ts` — exports a pure `generateSeedSql(): string` with a JSDoc comment (CONTRIBUTING.md) (imported by the generator test) and prints it only when run directly (`if (import.meta.main)`, Node ≥ 24.2). Points/arcs reference their grid with `(SELECT id FROM leyline_grids.grids WHERE slug = '<slug>')` since `id` is a serial that changes on every re-seed. Deterministic SQL: `BEGIN;`, `DELETE FROM leyline_grids.grids WHERE slug IN (...)` (cascades), inserts for grids, points (`ST_SetSRID(ST_MakePoint(lon, lat), 4326)`), arcs (`ST_SetSRID(ST_GeomFromGeoJSON('{"type":"MultiLineString",...}'), 4326)`), `GRANT USAGE ON SCHEMA leyline_grids TO :"ro_role"; GRANT SELECT ON ALL TABLES IN SCHEMA leyline_grids TO :"ro_role";`, `COMMIT;`. Coordinates rounded to 7 decimals so the output is byte-stable; `generator_version` = the package version. Text values are SQL-quoted by one helper (single quotes doubled), never interpolated raw.
- `db/migrations/20261210000000_create_leyline_grids.sql` — dbmate `-- migrate:up` / `-- migrate:down`:
  ```sql
  CREATE EXTENSION IF NOT EXISTS postgis;  -- normally already created by the postgis image in POSTGRES_DB; not dropped in down
  CREATE SCHEMA IF NOT EXISTS leyline_grids;
  CREATE TABLE leyline_grids.grids (
    id serial PRIMARY KEY,
    slug text UNIQUE NOT NULL,
    family text NOT NULL CHECK (family IN ('uvg', 'platonic')),
    name_en text NOT NULL, name_es text NOT NULL,
    description_en text, description_es text,
    anchor_lat double precision NOT NULL, anchor_lon double precision NOT NULL, bearing_deg double precision NOT NULL,
    color text NOT NULL,
    sources jsonb NOT NULL DEFAULT '[]',   -- [{title, url}]
    generator_version text NOT NULL
  );
  CREATE TABLE leyline_grids.points (
    grid_id int NOT NULL REFERENCES leyline_grids.grids(id) ON DELETE CASCADE,
    idx int NOT NULL, kind text NOT NULL,
    geom geometry(Point, 4326) NOT NULL,
    PRIMARY KEY (grid_id, idx)
  );
  CREATE TABLE leyline_grids.arcs (
    grid_id int NOT NULL REFERENCES leyline_grids.grids(id) ON DELETE CASCADE,
    idx int NOT NULL, kind text NOT NULL, length_deg double precision NOT NULL,
    geom geometry(MultiLineString, 4326) NOT NULL,
    PRIMARY KEY (grid_id, idx)
  );
  -- read-only grants are applied in the seed step, see edge cases
  ```
  down: `DROP SCHEMA leyline_grids CASCADE;`
- `server/index.js` — `export default function createRouter({ pool })` (with a JSDoc comment, per CONTRIBUTING.md) returning an Express Router:
  - `GET /:slug/lines.geojson` and `GET /:slug/points.geojson`. Slug checked against `/^[a-z0-9-]+$/` → 400 otherwise. One parameterized query each (`$1` = slug, never concatenated) building `json_build_object('type','FeatureCollection','features', coalesce(json_agg(...) FILTER (WHERE p.idx IS NOT NULL), '[]'))` from `leyline_grids.grids g LEFT JOIN` points/arcs `WHERE g.slug = $1 GROUP BY g.id` (so an unknown slug returns zero rows → 404, while a known grid always yields one row), feature properties: `grid` (slug), `name_en`, `name_es`, `kind`, `idx`, plus `length_deg` for lines. Unknown slug (no grid row) → 404 `{error}`.
  - Success: `Cache-Control: public, max-age=86400` (grids only change on re-seed). Any error/4xx: `Cache-Control: no-store`; 500 bodies are `{ error: "..." }` with no DB error text; `console.error` the cause.
- `catalog.json` — catalog fragment: one group, `id: "vibras-leyline-grids"`, name `"Ley Lines · Líneas Ley"`, with 7 `geojson` items (ids `vibras-leyline-grids-<slug>-lines` / `-points`, `url` relative like the existing leylines catalogs: `api/p/leyline-grids/<slug>/lines.geojson`): UVG lines (enabled by default), UVG points (styled by `kind`), and one lines layer per platonic solid; each with its colour and a `featureInfoTemplate` showing grid name en + es, `kind`, `idx`.
- `spec/*.test.ts` (geometry, generator) and `spec/server.test.js` (router), run by `node --test`.

### New: `apps/sacred-map/` (profile, config only)

- `profile.json` — `{ "name": "sacred-map", "plugins": ["@vibras/plugin-leyline-grids"] }`.
- `config.json` — copy of `apps/terriamap/wwwroot/config.json` with: `appName` "Vibras Sagradas – Mapa Sagrado", `initializationUrls: ["sacred-map"]`, `parameters.languageConfiguration: { enabled: true, languages: { en: "English", es: "Español" }, fallbackLanguage: "en" }` (it lives under `parameters` in the existing file, not top level), 3D default viewer mode.
- `init-base.json` — base init (camera on whole earth, empty catalog, basemap).
- `serverconfig.json` — copy of terriamap's with `pgHost/pgPort/pgUser/pgPass/pgDatabase` pointing at the sacred dev DB via placeholders filled from env by the Make target (no secrets committed), plus `"mapPlugins": [{ "name": "leyline-grids", "module": "@vibras/plugin-leyline-grids/server" }]`.
- `README.md` — what a profile is, how to add a plugin.

### New: `scripts/build-profile.mjs`

`node scripts/build-profile.mjs <profileDir> <outInitFile>`: reads `profile.json` + `init-base.json`, resolves each plugin's `catalog.json` (via `createRequire` from `apps/terriamap/package.json`), appends fragments to `catalog`, fails on duplicate catalog `id`s or a missing plugin, writes the merged init JSON. Exported pure function `mergeCatalog(base, fragments)` for testing, with a JSDoc comment (CONTRIBUTING.md). Test: `scripts/build-profile.spec.mjs` (node:test).

### New: `scripts/db-migrate.sh`

`scripts/db-migrate.sh <profileDir> [up|down|status|seed]`: for each plugin in `profile.json`, resolves the plugin dir with `node -e` + `createRequire("apps/terriamap/package.json").resolve("<pkg>/package.json")` and reads `vibras.schema` (and optional `vibras.seedCommand`) from it, then runs `pnpm exec dbmate --url "$SACRED_DATABASE_URL" --migrations-dir <pluginDir>/db/migrations --migrations-table <schema>_migrations --no-dump-schema <cmd>` (`down` = `dbmate rollback`). `seed` first runs the backbone file `scripts/db/ro-role.sql` once (creates the read-only role idempotently, see edge cases), then per plugin: if `vibras.seedCommand` is set, runs it with the plugin dir as cwd and pipes its stdout into `psql "$SACRED_DATABASE_URL" -v ON_ERROR_STOP=1 -v ro_role="$SACRED_PG_RO_USER" -f -`; otherwise runs `<pluginDir>/db/seed.sql` the same way. Per-plugin migrations table so plugins version independently. Fails if `SACRED_DATABASE_URL` is unset (load `.env` in the Make target, never echo it); `set -o pipefail` so a failing generator aborts the seed.

### New: `scripts/db/ro-role.sql`

Backbone file that creates the read-only role idempotently (see edge cases). Run by `db-migrate.sh seed` once, before any plugin seed, as `psql "$SACRED_DATABASE_URL" -v ON_ERROR_STOP=1 -v ro_role="$SACRED_PG_RO_USER" -v ro_password="$SACRED_PG_RO_PASSWORD" -f scripts/db/ro-role.sql`.

### New: `compose.sacred.yml`

Single `sacred_db` service (same `imresamu/postgis:17-3.6-alpine3.22` image), named volume `sacred_pgdata`, `127.0.0.1:${SACRED_PG_PORT:-5433}:5432`, healthcheck (`pg_isready -U ${SACRED_POSTGRES_USER} -d ${SACRED_POSTGRES_DB}`). Do NOT use `env_file: ./.env` like `compose.yml`: that would hand the container the leylines `POSTGRES_*` values. Map explicitly: `environment: { POSTGRES_USER: ${SACRED_POSTGRES_USER}, POSTGRES_PASSWORD: ${SACRED_POSTGRES_PASSWORD}, POSTGRES_DB: ${SACRED_POSTGRES_DB} }` (compose interpolates from `.env`). Use a distinct `container_name`/project name so it never collides with `leylines_db`. Separate from `compose.yml`, so leylines services are untouched.

### Modify: `packages/terriajs-server/lib/makeserver.js` (+ new `lib/mapPlugins.js`)

- `lib/mapPlugins.js`: `export async function mountMapPlugins(router, settings)` where `router` is the placeholder `express.Router()` already mounted at `/api/p` (NOT `app`: an `app.use` after makeserver returns would land behind `error404`/`error500` and never be reached). If `settings.mapPlugins` is absent/empty: resolve immediately, no pool. Else: first validate every `name` with `/^[a-z0-9-]+$/` and reject with a clear error before mounting anything; then create one `pg.Pool` from the `pg*` settings (`import pkg from "pg"; const { Pool } = pkg;` as in `api.js`) with `pool.on("error", console.error)`; for each plugin, inside its own try/catch: resolve `module` with `createRequire(path.join(process.cwd(), "package.json")).resolve(module)` (cwd is `apps/terriamap` under `gulp dev` and `/app` in Docker; absolute paths also resolve, used by tests), `await import(pathToFileURL(resolved).href)`, `router.use(\`/${name}\`, mod.default({ pool }))`; on failure `console.error` and continue. Node built-ins imported with the `node:` prefix (`node:module`, `node:path`, `node:url`) and relative imports with the `.js` extension (`import { mountMapPlugins } from "./mapPlugins.js"`), per `packages/terriajs-server/eslint.config.mjs` (`n/prefer-node-protocol`, `n/file-extension-in-import`). JSDoc comment on `mountMapPlugins` (CONTRIBUTING.md: public functions SHOULD have JSDoc).
- `makeserver.js`: one hook right after the existing leylines `app.use("/api", api(...))` block: `const mapPluginsRouter = express.Router(); app.use("/api/p", mapPluginsRouter); app.mapPluginsReady = mountMapPlugins(mapPluginsRouter, options.settings); app.mapPluginsReady.catch((err) => console.error(err));` (store the raw promise so tests can assert rejection; the separate `.catch` only prevents an unhandled rejection). `/api/p` does not collide with any leylines route in `api.js` (all have fixed non-`p` first segments), and the leylines router has no catch-all, so requests fall through to the plugin router. Note: makeserver returns an `https.Server` instead of `app` when `settings.https` is set; `mapPluginsReady` is only reachable on the returned value in the non-https case (fine for tests). Comment marks it as a Vibras hook.
- `packages/terriajs-server/spec/map-plugins.spec.js` + `spec/fixtures/fake-plugin.js` + `spec/fixtures/throwing-plugin.js` (factory throws). Fixture names must not end in `spec.js` (jasmine `spec_files: **/*[sS]pec.js`).

### Modify: `apps/terriamap/package.json`

Add `"@vibras/plugin-leyline-grids": "workspace:*"` to `dependencies` (not `devDependencies`: the Dockerfile's `pnpm --filter terriajs-map deploy --prod` must ship it in the runtime `node_modules`, and server + build script resolve it from `apps/terriamap`). Commit the updated `pnpm-lock.yaml` (it is tracked despite the `.gitignore` entry, and CI runs `pnpm install --frozen-lockfile`).

### Modify: changelogs

Per CONTRIBUTING.md and `.github/PULL_REQUEST_TEMPLATE.md` ("update CHANGES.md"), add entries under the existing "next release" headings:

- `packages/terriajs-server/CHANGES.md`: optional `mapPlugins` server setting mounts plugin routers under `/api/p/<name>`.
- `apps/terriamap/CHANGES.md`: adds `@vibras/plugin-leyline-grids` dependency and the `sacred-map` profile.

### Modify: `pnpm-workspace.yaml`

Add `- "packages/map-plugins/*"` to `packages:`.

### Modify: root `package.json`

Add devDependency `dbmate` (npm package bundling the binary).

### Modify: `Makefile`

New targets only (existing ones untouched): `sacred-db-up` (compose -f compose.sacred.yml up -d), `sacred-migrate`, `sacred-seed`, `sacred-build-profile` (runs build-profile → `apps/sacred-map/.generated/init/sacred-map.json`), `sacred-dev-config` (same backup+symlink loop as `dev-config` for `wwwroot/config.json`, `wwwroot/init/sacred-map.json`, and generates `serverconfig.json` from the profile with env-filled pg values), `sacred-dev` (all of the above + `pnpm dev`). `clean-dev` gets `wwwroot/init/sacred-map.json` added to its restore list. `.generated/` gitignored. `clean-dev` must also be made safe when `dev-config` never ran: today it does an unconditional `rm $(APP_DIR)/wwwroot/leylines-geodata` + `mkdir`, which fails (exit 1) when that path is still the real directory with `.gitkeep`, so `make clean-dev` after only `sacred-dev` would error. Guard it: only `rm` + `mkdir` + `touch .gitkeep` when it is a symlink (`[ -L ... ]`). This is the one behavioural edit to an existing target; leylines flow is unchanged. `sacred-dev-config` must reuse the same `serverconfig.json.bak` convention so `clean-dev` restores it.

### Modify: env templates

Create/update `.env.local.example`, `.env.staging.example`, `.env.prod.example` (keep existing `.env.example`) with names only: `SACRED_PG_PORT`, `SACRED_POSTGRES_DB`, `SACRED_POSTGRES_USER`, `SACRED_POSTGRES_PASSWORD`, `SACRED_PG_RO_USER`, `SACRED_PG_RO_PASSWORD`, `SACRED_DATABASE_URL` (migration/seed URL, write user; the example value must end in `?sslmode=disable`: dbmate uses lib/pq, whose default `sslmode` requires SSL, and the local postgis container has none, so `dbmate up` fails with "SSL is not enabled on the server"; the password must be URL-encoded). Also add `!.env.local.example`, `!.env.staging.example`, `!.env.prod.example` to `.gitignore`: it currently ignores `.env.*` with only `!.env.example` excepted, so the new templates would silently never be committed (`.dockerignore` excluding them is fine).

### Modify: `LEYLINES.md` → add short "Vibras maps (profiles + plugins)" section, or new `MAPS.md` linked from it.

### Modify: `MONOREPO.md`

Per `.github/PULL_REQUEST_TEMPLATE.md` ("I've updated relevant documentation"): add `packages/map-plugins/leyline-grids` / `@vibras/plugin-leyline-grids` to the "Packages" table, and its `lint` (`eslint .`) and `test` (`node --test`) rows to the "What the Turbo tasks actually run" table, which documents every package's task mapping.

## What stays unchanged

`packages/terriajs-server/lib/api.js` (leylines routes + schema allowlist), `leylines.js`/`postGIS.js`/`createCzml.js`, existing Make targets' behaviour (except the `clean-dev` symlink guard above), `compose.yml`, `compose.override.yml`, `compose.production.yml`, `.github/workflows/docker-release.yml`, `apps/terriamap/wwwroot/init/leylines*.json`, `wwwroot/catalogs/*`, `apps/terriamap/plugins.ts` (no client plugin needed yet), `packages/terriajs/**` (no upstream library edits), `UvgGridFunction.ts`.

## Edge cases

- `mapPlugins` missing (leylines deploy, upstream tests) → no pool created, nothing mounted, behaviour identical to today.
- Plugin module fails to import / throws in `createRouter` → logged, other plugins still mount, server keeps running; requests to that plugin 404.
- Invalid plugin name (`../x`, uppercase) → throws at mount time with a clear message.
- Grid with no rows / unknown slug → 404 `{error}`, `no-store`. Bad slug (`../x`, uppercase) → 400, `no-store`.
- DB down → 500 JSON, server does not crash (pool `error` handler).
- Seed run twice → identical row counts (delete-then-insert per slug inside one transaction); `generator_version` updated.
- Migration `down` then `up` → clean round trip.
- Read-only role: server uses the RO user. Nothing creates that role today (the postgis image only creates `POSTGRES_USER`), and dbmate has no variables. So the backbone file `scripts/db/ro-role.sql` creates it with `SELECT format('CREATE ROLE %I LOGIN PASSWORD %L', :'ro_role', :'ro_password') WHERE NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = :'ro_role') \gexec` (psql variables are not interpolated inside `DO $$ ... $$` bodies, hence `\gexec`), and each plugin seed ends with `GRANT USAGE ON SCHEMA <schema> TO :"ro_role"; GRANT SELECT ON ALL TABLES IN SCHEMA <schema> TO :"ro_role";`. Idempotent on re-run. Migration `down` + `up` drops the grants, so the verification re-runs seed afterwards.
- Antimeridian: arcs crossing ±180° are split into MultiLineString parts; no rendered "slash" across the globe.
- Poles: densified arcs through or near a pole stay valid (slerp is pole-safe; at an exact pole the longitude is copied from the neighbouring point).
- Floating point: edge detection uses a 1e-9 rad tolerance on the minimum vertex distance; SQL coordinates rounded to 7 decimals for byte-stable output.
- Catalog item names in two languages: verify whether TerriaJS translates catalog `name` via `translate#` keys + `languageOverrides.json`. If yes → use keys and ship `es`/`en` overrides in the profile. If not (expected, see due diligence) → bilingual names such as "Ley Lines · Líneas Ley". Popups show both languages either way in v1.
- Duplicate catalog `id` across plugins → build-profile fails loudly.
- `make clean-dev` after `sacred-dev` restores all repo files (config.json, serverconfig.json, init).

## Test scenarios

1. `packages/terriajs-server/spec/map-plugins.spec.js` (jasmine + supertest, existing style from `feedback.spec.js`):
   - no `mapPlugins` → `GET /api/p/x/anything` 404, `mapPluginsReady` resolves.
   - fixture plugin `{name:"fake", module:<abs path to fixture>}` → `GET /api/p/fake/ping` 200 `"pong"`.
   - name `"../evil"` → `mapPluginsReady` rejects, nothing mounted (valid sibling plugin in the same list is also not mounted).
   - fixture that throws in factory → other plugin still mounted.
   - existing `/api/...` leylines routes still mounted (route stack check).
2. `packages/map-plugins/leyline-grids` (`node --test`):
   - geometry: vertex/edge counts tetrahedron 4/6, cube 8/12, octahedron 6/12, icosahedron 12/30, dodecahedron 20/30, UVG 62 points / 180 arcs (60 per kind).
   - every edge of each platonic solid has the same angular length: tetrahedron ≈ 109.4712°, cube ≈ 70.5288°, octahedron = 90°, icosahedron ≈ 63.4349°, dodecahedron ≈ 41.8103°.
   - every densified UVG arc lies on one great circle: for each point p, `|n·p| < 1e-12` with n the normalized cross product of its endpoints (checked on the unrounded `densify` unit vectors / `buildGrid` output, not the 7-decimal SQL, whose rounding alone is ~1e-9 rad).
   - `orient` puts vertex 0 at the anchor to 1e-9° and its reference neighbour on the requested bearing to 1e-9°.
   - UVG numbering: all 62 computed points match the published table (`UVG_PUBLISHED_POINTS`) within 0.01°, each number used exactly once; point 61 at lat 90, point 62 at lat -90, point 1 at 31.72 N / 31.2 E.
   - inscribed solids: every platonic vertex coincides (≤ 1e-9 rad) with a UVG point of the expected kind (icosa/dodeca/edge); octahedron vertices pairwise 90° or 180° apart; tetrahedron edges ≈ 109.4712°; dodecahedron layer contains published point 2, octahedron contains point 1.
   - `densify`: endpoints preserved; consecutive points ≤ `stepDeg` apart.
   - antimeridian: a synthetic arc from 170°E to 170°W yields 2 parts, none with a consecutive |Δlon| > 180, the first ending at lon 180 and the second starting at lon -180 with the same lat.
   - generator (calls `generateSeedSql()` directly): two runs produce identical SQL; output has 6 grid inserts, 62 UVG points, 180 UVG arcs, ends with the grants and `COMMIT;`.
   - router (supertest against `express().use(createRouter({ pool }))`, stub pool): FeatureCollection → 200, JSON, `cache-control: public, max-age=86400`; no grid row → 404 `no-store`; slug `..%2Fx` and `UVG` → 400 and the pool is never called (a raw `/../x/lines.geojson` would not match the route at all and give Express's 404, so the test must send the encoded form); pool reject → 500 `{error}`, `no-store`; SQL targets `leyline_grids.` and passes the slug as `$1`.
3. `scripts/build-profile.spec.mjs` (node:test): merges 1 fragment into base; duplicate id → throws; missing plugin → throws.
4. Integration (scripted in verification): real PostGIS via `compose.sacred.yml`, migrate, seed twice: 6 grids, UVG 62 points / 180 arcs, `ST_IsValid` true for all arcs; `curl /api/p/leyline-grids/uvg/lines.geojson | jq '.features | length'` = 180 and `/uvg/points.geojson` = 62.
5. Browser (Playwright/Chrome, manual): globe loads in 3D, "Ley Lines · Líneas Ley" group in the catalog, UVG lines on by default and following the globe smoothly (no straight chords, no antimeridian slash), points popup shows en + es, platonic layers toggle, language switcher shows English/Español.

## Verification

```bash
git status                                   # only intended files changed
pnpm install
pnpm --filter terriajs-server test           # includes map-plugins.spec.js, all existing specs still pass
pnpm --filter @vibras/plugin-leyline-grids test && pnpm --filter @vibras/plugin-leyline-grids lint && pnpm --filter @vibras/plugin-leyline-grids typecheck
node --test scripts/build-profile.spec.mjs
cp .env.local.example .env   # fill values locally, never commit
make sacred-db-up && make sacred-migrate && make sacred-seed && make sacred-seed   # second seed = idempotency
scripts/db-migrate.sh apps/sacred-map down && scripts/db-migrate.sh apps/sacred-map up && make sacred-seed
make sacred-dev   # then:
curl -s localhost:3001/api/p/leyline-grids/uvg/lines.geojson | jq '.features | length'    # 180
curl -s localhost:3001/api/p/leyline-grids/uvg/points.geojson | jq '.features | length'   # 62
curl -sI localhost:3001/api/p/leyline-grids/uvg/lines.geojson | grep -i cache-control
# browser: http://localhost:3001 → 3D globe, ley-line grids, en/es switch
make clean-dev && git status                 # repo files restored
pnpm --filter terriajs-map typecheck && pnpm --filter terriajs-map lint && pnpm --filter terriajs-server lint   # map-plugins.spec.js and lib/mapPlugins.js must pass n/prefer-node-protocol + n/file-extension-in-import
pnpm format:check                            # CI runs this; new files must be oxfmt-clean
git status --ignored | grep -E "\.env\.(local|staging|prod)\.example"   # must NOT be listed as ignored
```

## Due diligence record

This section records what the due-diligence pass (2026-12-10, second run) concluded about the external facts this plan cites or defers. Later passes (including the implementation-phase fact check) read it. No pass may treat a line here as a reason to skip a verification: it records what was concluded once, not what is true now. A human who edits a corresponding fact by hand should **delete** the line rather than update it, so this section never asserts something nobody checked.

- SETTLED: UVG orientation `anchorLat: 26.56505117707799, anchorLon: 67.2, bearingDeg: 0` (icosahedron vertex at the North Pole; point 1 = icosahedron edge midpoint at 31.72 N / 31.2 E) (verified against the Becker-Hagens EarthStar point table https://vortexmaps.com/grid-points.shtml, "© 1984 The EarthStar Globe by Bethe Hagens and Bil Becker"; all 62 rows reproduced numerically to ≤ 0.005°)
- SETTLED: Becker-Hagens describe the grid as "anchored to the north and south axial poles and the Great Pyramid at Gizeh", 62 points, 15 great circles, 120 identical triangles (verified against https://vortexmaps.com/bethe-hagens/bethe-hagens-planetary-grid-new-synthesis.php, William Becker and Bethe Hagens, 1984); the plan's 62 points / 180 arcs = V/E of the disdyakis triacontahedron (62 − 180 + 120 = 2)
- SETTLED: a citable published UVG point numbering exists, points 1–62 with 61 = North Pole, 62 = South Pole (verified against https://vortexmaps.com/grid-points.shtml)
- SETTLED: `import.meta.main` added in Node v24.2.0 / v22.18.0, Stability 1.0 Early development (verified against nodejs.org/api/esm.html); typed as `main: boolean` in `@types/node@24.10.13` (the lockfile's resolution of `catalog:types` `^24.3.1`, verified against unpkg module.d.ts)
- SETTLED: Node 24.22 runs `.ts` by type stripping without a flag, stable since v24.12.0; no elision of type-only imports, `.ts` extension required, enums/runtime namespaces/parameter properties unsupported, tsconfig ignored, `.ts` under `node_modules` refused (verified against nodejs.org/api/typescript.html)
- SETTLED: `erasableSyntaxOnly` introduced in TypeScript 5.8 (verified against the TS 5.8 release notes); `typescript: catalog:build` resolves to `@typescript/typescript6@6.0.2` (verified against `pnpm-lock.yaml`)
- SETTLED: `?sslmode=disable` needed, dbmate requires TLS by default; flags `--migrations-dir`, `--migrations-table`, `--no-dump-schema`, commands `up`, `rollback` (`down` alias), `status` (verified against github.com/amacneil/dbmate README)
- SETTLED: `dbmate` npm 2.39.0, bin `dbmate`, binaries via `@dbmate/<platform>` optionalDependencies (verified against registry.npmjs.org)
- SETTLED: `imresamu/postgis:17-3.6-alpine3.22` (verified against Docker Hub tag API: active)
- SETTLED: catalog:lint `typescript-eslint: 8.71.2`, `eslint: 10.12.0`, `eslint-plugin-n: 18.4.1`, `@eslint/js: 10.0.1`, `@eslint/json: 2.1.1`, `globals: 17.13.0`, `eslint-config-prettier: 10.1.8`; `"express": "catalog:runtime"` = `^5.2.1`; `"supertest": "^7.2.2"` (verified against `pnpm-workspace.yaml`, `pnpm-lock.yaml` and `packages/terriajs-server/package.json`)
- SETTLED: `languageConfiguration` lives under `parameters` in `apps/terriamap/wwwroot/config.json` (verified against the local file)
- SETTLED (user decision 2026-12-10): platonic solids are inscribed in the UVG frame (icosahedron = UVG icosa points, dodecahedron = UVG dodeca points, octahedron on 3 perpendicular edge-midpoint axes, cube + tetrahedron on dodecahedron vertices)
- SETTLED (user decision 2026-12-10): UVG point `idx` = published Becker-Hagens number 1–62, matched by coordinates within 0.01°
- OPEN (deferred): whether TerriaJS translates catalog item `name` via `translate#` keys + `languageOverrides.json`; docs.terria.io lists only `helpContent`/`helpContentTerms` as translatable, so the bilingual-name fallback is the likely outcome

## Implementation steps

Verification commands used below (discovered from `package.json` files; no `CLAUDE.md` in the repo):
plugin `pnpm --filter @vibras/plugin-leyline-grids test|lint|typecheck` (`node --test`, `eslint .`, `tsc --noEmit`);
server `pnpm --filter terriajs-server test` (jasmine) and `pnpm --filter terriajs-server lint`;
map `pnpm --filter terriajs-map typecheck` / `lint`; formatting `pnpm format:check` (oxfmt; fix with `pnpm format`).
Each step ends with a format check on the files it touched and one commit.

### Step 1: Plugin package scaffold + core geometry (vec3, solids, orient, lines)

- **Files**:
  - create `packages/map-plugins/leyline-grids/spec/geometry.test.ts`
  - create `packages/map-plugins/leyline-grids/package.json`, `eslint.config.mjs`, `tsconfig.json`
  - create `packages/map-plugins/leyline-grids/src/geometry/vec3.ts`, `solids.ts`, `orient.ts`, `lines.ts`
  - modify `pnpm-workspace.yaml` (add `- "packages/map-plugins/*"`), `pnpm-lock.yaml` (via `pnpm install`)
- **Do**:
  - Write `spec/geometry.test.ts` first (node:test + node:assert, relative imports with `.ts`, `import type` for types).
  - `package.json` exactly as in Files → `packages/map-plugins/leyline-grids/` (name, version `0.1.0`, `private`, `type: module`, `engines.node >=24`, the four `exports` incl. `./package.json` and `./geometry` → `./src/geometry/index.ts`, `vibras: { schema: "leyline_grids", seedCommand: "node scripts/generate-seed.ts" }`, scripts `test`/`lint`/`typecheck`, no `dev` script, deps/devDeps with the listed catalogs). `./server` and `./catalog.json` exports point at files created in Step 3; that is fine.
  - `eslint.config.mjs`: mirror `packages/terriajs-server/eslint.config.mjs` + a `**/*.ts` block with `typescript-eslint` (`tseslint.configs.recommended`, like `packages/design-system/icons`), same `n/*` rules, `globals.node` only.
  - `tsconfig.json`: `noEmit`, `strict`, `allowImportingTsExtensions`, `erasableSyntaxOnly`, `verbatimModuleSyntax`, `resolveJsonModule`, `types: ["node"]`, `module`/`moduleResolution: nodenext`, `include: ["src","scripts","spec"]`.
  - `vec3.ts`: `type Vec3 = [number, number, number]`; `fromLatLon(lat, lon)`, `toLatLon(v)` (returns `{lat, lon}` in degrees), `cross`, `dot`, `normalize`, `slerp(a, b, t)`, `angle(a, b)` (radians, numerically stable via atan2(|a×b|, a·b)), `rotationMatrix(axis, angleRad)` + `applyMatrix(m, v)`. JSDoc on each.
  - `solids.ts`: `tetrahedron()`, `cube()`, `octahedron()`, `icosahedron()` (cyclic permutations of `(0, ±1, ±φ)`), `dodecahedron()` (normalized icosahedron face centres), each returning `{ vertices: Vec3[], edges: [number, number][] }` on the unit sphere; one shared `deriveEdges(vertices)` = all pairs at the minimum angular distance within 1e-9 rad. Icosahedron faces also exposed (`icosahedronFaces()` = triples of mutually adjacent vertices) for Step 2. No hand-typed edge lists.
  - `orient.ts`: `orient(points: Vec3[], { anchorLat, anchorLon, bearingDeg }, refIndex = 0, neighbourIndex)` returning rotated points: rotate `points[refIndex]` onto the anchor, then rotate about the anchor axis so the great-circle initial bearing from anchor to `points[neighbourIndex]` equals `bearingDeg`. Also export `orientationMatrix(...)` so Step 2 can apply the same rotation to other point sets.
  - `lines.ts`: `densify(a, b, stepDeg = 0.5): Vec3[]` via slerp, endpoints preserved, `n = ceil(angle/step)` segments; `toLonLatParts(points: Vec3[]): number[][][]` splitting at the antimeridian (interpolated crossing lat appended at ±180 to the first part and prepended at ∓180 to the next; at an exact pole copy lon from the neighbouring point).
- **Test** (`spec/geometry.test.ts`):
  - vertex/edge counts: tetrahedron 4/6, cube 8/12, octahedron 6/12, icosahedron 12/30, dodecahedron 20/30; all vertices unit length.
  - per solid all edges have equal angle: 109.4712°, 70.5288°, 90°, 63.4349°, 41.8103° (tolerance 1e-4°).
  - `orient` on the icosahedron with an arbitrary anchor (e.g. 26.565°, 67.2°, bearing 0 and bearing 37) puts vertex 0 at the anchor to 1e-9° and the neighbour at the requested bearing to 1e-9°.
  - `densify`: endpoints equal input, consecutive angle ≤ stepDeg, every point `|n·p| < 1e-12` with n = normalized cross of endpoints.
  - `toLonLatParts`: arc 170°E → 170°W (lat 10) gives 2 parts, no consecutive |Δlon| > 180, part 1 ends at lon 180, part 2 starts at lon -180, same lat; a non-crossing arc gives 1 part; an arc through the North Pole produces no NaN lon.
- **Verify**: `pnpm install` (lockfile updated, workspace sees the package); `pnpm --filter @vibras/plugin-leyline-grids test` all pass; `... lint` and `... typecheck` exit 0; `pnpm format:check` clean for the new files.

### Step 2: UVG grid, published numbering, inscribed solids, `buildGrid`, grid definitions

- **Files**:
  - create `packages/map-plugins/leyline-grids/spec/uvg.test.ts`
  - create `packages/map-plugins/leyline-grids/src/geometry/uvg-points.ts`, `uvg.ts`, `index.ts`
  - create `packages/map-plugins/leyline-grids/src/grids.ts`
- **Do**:
  - Write `spec/uvg.test.ts` first.
  - `uvg-points.ts`: `export const UVG_PUBLISHED_POINTS: [number, number, number][]` (number, lat, lon) for all 62 points, transcribed from https://vortexmaps.com/grid-points.shtml (fetch the page; comment cites the URL and "© 1984 The EarthStar Globe by Bethe Hagens and Bil Becker"). 61 = (90, 0), 62 = (-90, 0), 1 = (31.72, 31.2). Signs: S latitudes and W longitudes negative.
  - `uvg.ts`: `buildUvg(def)` builds the disdyakis triacontahedron from the canonical icosahedron: 12 vertices `kind: "icosa"`, 20 face centres `"dodeca"`, 30 edge midpoints `"edge"` (all normalized); arcs: 60 half-edges `"icosa-edge"` (vertex→midpoint), 60 `"centre-vertex"`, 60 `"centre-midpoint"`. Rotate all with the orientation from Step 1 (`anchorLat 26.56505117707799`, `anchorLon 67.2`, `bearingDeg 0`; vertex 0 = the canonical icosahedron vertex chosen as reference, reference neighbour = the vertex that must land on the North Pole; pick canonical indices so that holds and document them). Assign point `idx` by matching each rotated point to `UVG_PUBLISHED_POINTS` within 0.01°; throw on unmatched or double match. Arc `idx` 0–179 internal, deterministic order.
  - Inscribed platonic solids (in `uvg.ts` or `index.ts`): select vertices from the oriented UVG points: icosahedron = 12 icosa; dodecahedron = 20 dodeca; octahedron = the 3 mutually perpendicular edge-midpoint axes whose triple contains published point 1; cube = of the 2 cubes of 8 dodeca points containing point 2 (cube edge ≈ 70.5288°), the one with the lower sum of published numbers; tetrahedron = the 4 alternate cube vertices including point 2. Edges via `deriveEdges`.
  - `index.ts`: re-export all public geometry + `buildGrid(def)` returning `{ points: [{ idx, kind, lon, lat }], arcs: [{ idx, kind, lengthDeg, parts }] }` where arcs are densified (0.5°) and split by `toLonLatParts`. For platonic grids `points` = their vertices (kind = the source UVG kind, idx = published number) and arcs = edges with `kind: "edge"` (or the solid slug). Also expose an unrounded variant / the Vec3 densified arcs so the great-circle test can run on unit vectors. JSDoc on every export.
  - `grids.ts`: `export const GRIDS` with slugs `uvg`, `tetrahedron`, `cube`, `octahedron`, `dodecahedron`, `icosahedron`; fields `{ slug, family, solid, name_en, name_es, description_en, description_es, anchorLat, anchorLon, bearingDeg, color, sources }`. All store the UVG orientation values. Descriptions must not claim a grid point sits on the Great Pyramid. `sources` URLs real (the two vortexmaps URLs from the plan, plus Wikipedia pages for the solids); check each with `curl -sI` (expect 200/301).
- **Test** (`spec/uvg.test.ts`):
  - UVG: 62 points (12/20/30 by kind), 180 arcs (60 per kind).
  - numbering: every point matched within 0.01°, idx set = 1..62; idx 61 lat 90, idx 62 lat -90, idx 1 at 31.72 N / 31.2 E (±0.01°).
  - every densified UVG arc lies on one great circle (`|n·p| < 1e-12`, unrounded unit vectors).
  - inscribed solids: counts 4/6, 8/12, 6/12, 12/30, 20/30; each vertex coincides (≤ 1e-9 rad) with a UVG point of expected kind (tetra/cube/dodeca → dodeca, octa → edge, icosa → icosa); octahedron vertices pairwise 90° or 180°; tetrahedron edges ≈ 109.4712°; cube edges ≈ 70.5288°; dodecahedron contains point 2, octahedron contains point 1; selection is deterministic across two calls.
  - `GRIDS` has 6 unique slugs matching `/^[a-z0-9-]+$/`, all with en + es names and ≥ 1 source.
- **Verify**: `pnpm --filter @vibras/plugin-leyline-grids test` (Step 1 + Step 2 tests) pass; `lint` and `typecheck` exit 0; `pnpm format:check` clean.

### Step 3: Seed generator, migration, router, catalog fragment, MONOREPO docs

- **Files**:
  - create `packages/map-plugins/leyline-grids/spec/generator.test.ts`, `spec/server.test.js`
  - create `packages/map-plugins/leyline-grids/scripts/generate-seed.ts`
  - create `packages/map-plugins/leyline-grids/db/migrations/20261210000000_create_leyline_grids.sql`
  - create `packages/map-plugins/leyline-grids/server/index.js`, `catalog.json`
  - modify `MONOREPO.md`
- **Do**:
  - Tests first.
  - `generate-seed.ts`: `export function generateSeedSql(): string` (JSDoc) + `if (import.meta.main) process.stdout.write(generateSeedSql())`. Version from `import pkg from "../package.json" with { type: "json" }`. Output exactly as in the plan: `BEGIN;`, `DELETE ... WHERE slug IN (...)`, grid inserts (sources as `'<json>'::jsonb`), point inserts with `(SELECT id FROM leyline_grids.grids WHERE slug = '<slug>')` and `ST_SetSRID(ST_MakePoint(lon, lat), 4326)`, arc inserts with `ST_SetSRID(ST_GeomFromGeoJSON('{"type":"MultiLineString",...}'), 4326)`, the two `GRANT ... TO :"ro_role";` lines, `COMMIT;`. Coordinates to 7 decimals (normalize `-0`). One `sqlQuote` helper for every text value.
  - Migration file: verbatim SQL from the plan with `-- migrate:up` / `-- migrate:down` (`DROP SCHEMA leyline_grids CASCADE;`).
  - `server/index.js`: `export default function createRouter({ pool })` (JSDoc) with `GET /:slug/lines.geojson` and `/:slug/points.geojson`; slug regex → 400; parameterized `$1` query with `LEFT JOIN ... WHERE g.slug = $1 GROUP BY g.id`, `coalesce(json_agg(...) FILTER (WHERE x.idx IS NOT NULL), '[]')`, `ST_AsGeoJSON(geom)::json`; feature properties `grid`, `name_en`, `name_es`, `kind`, `idx` (+ `length_deg` for lines); 0 rows → 404 `{error}`; success `Cache-Control: public, max-age=86400`; 4xx/5xx `no-store`; 500 `{error:"Internal server error"}` + `console.error`. Node built-ins with `node:` prefix, relative imports with `.js`.
  - `catalog.json`: group `vibras-leyline-grids`, name "Ley Lines · Líneas Ley", 7 `geojson` items (`vibras-leyline-grids-uvg-lines` enabled by default, `-uvg-points` styled by `kind`, 5 solid lines layers), relative urls `api/p/leyline-grids/<slug>/lines.geojson`, colours from `GRIDS`, `featureInfoTemplate` showing name_en / name_es, kind, idx. Bilingual names (translation of catalog names is OPEN; keep the fallback).
  - `MONOREPO.md`: add the package to the "Packages" table and its `lint` (`eslint .`) / `test` (`node --test`) rows to the "What the Turbo tasks actually run" table.
- **Test**:
  - generator: two calls byte-identical; 6 grid INSERTs; 62 point rows and 180 arc rows for `uvg`; starts with `BEGIN;`, ends with the grants then `COMMIT;`; a value containing `'` is doubled (test `sqlQuote` directly if exported).
  - router (supertest, stub pool `{ query: async () => ({ rows: [...] }) }`): FeatureCollection → 200, `application/json`, `cache-control: public, max-age=86400`; `rows: []` → 404 `no-store`; `/..%2Fx/lines.geojson` and `/UVG/lines.geojson` → 400 and `query` never called; rejecting pool → 500 `{error}` without DB text, `no-store`; captured SQL contains `leyline_grids.` and params equal `[slug]`; both lines and points routes covered.
  - `catalog.json` parses, 7 items, all ids unique and prefixed `vibras-leyline-grids-` (can live in generator.test.ts).
- **Verify**: `pnpm --filter @vibras/plugin-leyline-grids test|lint|typecheck` all pass; `node packages/map-plugins/leyline-grids/scripts/generate-seed.ts | tail -3` shows grants + `COMMIT;`; `pnpm format:check` clean.

### Step 4: Server hook `mountMapPlugins` in terriajs-server

- **Files**:
  - create `packages/terriajs-server/spec/map-plugins.spec.js`, `spec/fixtures/fake-plugin.js`, `spec/fixtures/throwing-plugin.js`
  - create `packages/terriajs-server/lib/mapPlugins.js`
  - modify `packages/terriajs-server/lib/makeserver.js`, `packages/terriajs-server/CHANGES.md`
- **Do**:
  - Spec + fixtures first (style of `spec/feedback.spec.js`; fixture names must not match `*[sS]pec.js`). `fake-plugin.js`: default export `() => router` with `GET /ping` → `"pong"`. `throwing-plugin.js`: factory throws.
  - `lib/mapPlugins.js`: `export async function mountMapPlugins(router, settings)` exactly as specified in the plan (validate all names first and reject before mounting anything; lazily create one `pg.Pool` with `pool.on("error", console.error)`; resolve via `createRequire(path.join(process.cwd(), "package.json")).resolve(module)`; `await import(pathToFileURL(resolved).href)`; per-plugin try/catch with `console.error`). JSDoc. `node:` prefixes, `.js` relative imports.
  - `makeserver.js`: right after the leylines `app.use("/api", api(...))` block add the Vibras hook (`express.Router()` mounted at `/api/p`, `app.mapPluginsReady = mountMapPlugins(...)`, separate `.catch(console.error)`), with a "Vibras hook" comment.
  - `CHANGES.md`: entry under the next-release heading: optional `mapPlugins` setting mounts plugin routers under `/api/p/<name>`.
- **Test** (`map-plugins.spec.js`): no `mapPlugins` → `GET /api/p/x/anything` 404 and `mapPluginsReady` resolves; `{name:"fake", module:<abs fixture path>}` → `GET /api/p/fake/ping` 200 `"pong"`; `"../evil"` alongside a valid one → `mapPluginsReady` rejects and `/api/p/fake/ping` 404; throwing fixture + fake → fake still 200; leylines `/api` router still present in the app's route stack. Supply `pg*` settings dummies; pool must not connect (no queries made).
- **Verify**: `pnpm --filter terriajs-server test` (new spec + all existing specs pass); `pnpm --filter terriajs-server lint` exit 0; `pnpm format:check` clean.

### Step 5: `sacred-map` profile, build-profile script, terriamap dependency

- **Files**:
  - create `scripts/build-profile.spec.mjs`, `scripts/build-profile.mjs`
  - create `apps/sacred-map/profile.json`, `config.json`, `init-base.json`, `serverconfig.json`, `README.md`
  - modify `apps/terriamap/package.json` (+ `pnpm-lock.yaml`), `apps/terriamap/CHANGES.md`
- **Do**:
  - Spec first (node:test).
  - `build-profile.mjs`: `export function mergeCatalog(base, fragments)` (JSDoc; returns new object with fragments appended to `catalog`, throws on any duplicate `id` anywhere in the tree, recursing into `members`); CLI `node scripts/build-profile.mjs <profileDir> <outInitFile>` reads `profile.json` + `init-base.json`, resolves each `<plugin>/catalog.json` via `createRequire(<repo>/apps/terriamap/package.json)`, throws a clear error for a missing plugin, creates the out dir, writes pretty JSON. Run CLI only when executed directly.
  - `apps/sacred-map/*` as in the plan: `profile.json`; `config.json` copied from `apps/terriamap/wwwroot/config.json` with `appName`, `initializationUrls: ["sacred-map"]`, `parameters.languageConfiguration` (en/es, fallback en), 3D default viewer mode; `init-base.json` (whole-earth camera, empty catalog, basemap); `serverconfig.json` copied from `apps/terriamap/serverconfig.json` with placeholder `pg*` values (e.g. `"__SACRED_PG_HOST__"`, documented in README; filled by the Make target in Step 6) and `mapPlugins: [{ name: "leyline-grids", module: "@vibras/plugin-leyline-grids/server" }]`; `README.md` (what a profile is, how to add a plugin).
  - `apps/terriamap/package.json`: `"@vibras/plugin-leyline-grids": "workspace:*"` in `dependencies`; run `pnpm install`, commit the lockfile. `apps/terriamap/CHANGES.md` entry.
  - Add `.generated/` to `.gitignore` (or `apps/sacred-map/.gitignore`).
- **Test** (`scripts/build-profile.spec.mjs`): merging 1 fragment into a base yields base catalog + fragment; duplicate id (top-level and nested in `members`) throws; missing plugin name → CLI/resolve function throws with the package name in the message; real run against `apps/sacred-map` produces a catalog containing `vibras-leyline-grids`.
- **Verify**: `pnpm install`; `node --test scripts/build-profile.spec.mjs` passes; `node scripts/build-profile.mjs apps/sacred-map apps/sacred-map/.generated/init/sacred-map.json && jq '.catalog[].id' apps/sacred-map/.generated/init/sacred-map.json`; `node -e "import('@vibras/plugin-leyline-grids/server')"` run from `apps/terriamap` resolves; `pnpm --filter terriajs-map typecheck` exit 0; `pnpm format:check` clean.

### Step 6: Dev DB, migrations/seed tooling, Make targets, env templates, docs, end-to-end check

- **Files**:
  - create `compose.sacred.yml`, `scripts/db-migrate.sh` (executable), `scripts/db/ro-role.sql`
  - create `.env.local.example`, `.env.staging.example`, `.env.prod.example`
  - modify `Makefile`, `.gitignore`, root `package.json` (+ `pnpm-lock.yaml`), `LEYLINES.md` (or new `MAPS.md` linked from it)
- **Do**:
  - `compose.sacred.yml`: `sacred_db` service per plan (image `imresamu/postgis:17-3.6-alpine3.22`, explicit `environment` mapping from `SACRED_*`, no `env_file`, `127.0.0.1:${SACRED_PG_PORT:-5433}:5432`, volume `sacred_pgdata`, healthcheck, distinct `name:` / `container_name`).
  - Root `package.json`: devDependency `dbmate` (`^2.39.0`); `pnpm install`.
  - `scripts/db/ro-role.sql`: `SELECT format('CREATE ROLE %I LOGIN PASSWORD %L', :'ro_role', :'ro_password') WHERE NOT EXISTS (...) \gexec`.
  - `scripts/db-migrate.sh <profileDir> [up|down|status|seed]`: `set -euo pipefail`; fail if `SACRED_DATABASE_URL` unset (never echo it); read plugins from `profile.json`; resolve each plugin dir + `vibras.schema`/`vibras.seedCommand` via `node -e` + `createRequire("apps/terriamap/package.json")`; dbmate flags as in the plan (`down` → `rollback`); `seed` runs ro-role.sql once, then per plugin pipes `seedCommand` stdout (cwd = plugin dir) or `db/seed.sql` into `psql ... -v ON_ERROR_STOP=1 -v ro_role=... -f -`.
  - Env templates with names only (`SACRED_PG_PORT`, `SACRED_POSTGRES_DB`, `SACRED_POSTGRES_USER`, `SACRED_POSTGRES_PASSWORD`, `SACRED_PG_RO_USER`, `SACRED_PG_RO_PASSWORD`, `SACRED_DATABASE_URL` example ending `?sslmode=disable`, note URL-encoding); `.gitignore` gets `!.env.local.example`, `!.env.staging.example`, `!.env.prod.example`.
  - `Makefile`: new targets `sacred-db-up`, `sacred-migrate`, `sacred-seed`, `sacred-build-profile`, `sacred-dev-config`, `sacred-dev` (each loads `.env` without echoing; add to `.PHONY`). `sacred-dev-config` backs up `serverconfig.json` with the existing `.bak` convention, generates it from `apps/sacred-map/serverconfig.json` filling placeholders from env (pgHost `localhost`, port `SACRED_PG_PORT`, RO user/password, db), and backup+symlinks `wwwroot/config.json` → `apps/sacred-map/config.json` and `wwwroot/init/sacred-map.json` → generated init. `clean-dev`: add `wwwroot/init/sacred-map.json` to the restore list and guard the `leylines-geodata` `rm`/`mkdir`/`touch` with `[ -L ... ]`. No other behaviour changes.
  - Docs: short "Vibras maps (profiles + plugins)" section in `LEYLINES.md` (or `MAPS.md` linked from it): profiles, plugins, `/api/p/<name>`, Make targets, env vars.
- **Test**: no new unit tests; this step runs the plan's integration scenario 4 and the manual browser scenario 5.
- **Verify** (the plan's Verification block, in order): `pnpm install`; `cp .env.local.example .env` with local values (never committed, never printed); `make sacred-db-up && make sacred-migrate && make sacred-seed && make sacred-seed`; psql checks: 6 grids, UVG 62 points / 180 arcs, `SELECT bool_and(ST_IsValid(geom)) FROM leyline_grids.arcs` true, counts unchanged after second seed; `scripts/db-migrate.sh apps/sacred-map down && scripts/db-migrate.sh apps/sacred-map up && make sacred-seed`; `make sacred-dev`, then `curl` lines = 180, points = 62, `cache-control: public, max-age=86400`; browser check (3D globe, catalog group, UVG lines default, en/es popups, language switcher); `make clean-dev && git status` shows repo files restored (also run `make clean-dev` on a clean tree: exit 0); `pnpm --filter terriajs-map lint`; `pnpm --filter terriajs-server lint`; `pnpm format:check`; `git status --ignored | grep -E "\.env\.(local|staging|prod)\.example"` prints nothing. Report any step that could not be run (e.g. no Docker) explicitly.
