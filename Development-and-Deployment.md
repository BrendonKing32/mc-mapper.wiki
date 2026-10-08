# Development and Deployment

## Local development

Install Node.js and npm, then run from the repository root:

```sh
npm install
npm run dev
```

The main project commands are:

| Command | Purpose |
| --- | --- |
| `npm test` | Run the Vitest test suite. |
| `npm run build` | Type-check with TypeScript and build the static site with Vite into `dist/`. |
| `npm run preview` | Preview the production build locally. |
| `npm run wasm` | Rebuild `public/wasm/cubiomes.wasm` using wasi-sdk (downloaded into `.cache/`). |
| `npm run deploy` | Build and deploy with Wrangler. |

The committed WASM file is used by the app and tests. Rebuild it after changing the wrapper or vendored generator.

## Cloudflare deployment

The site is configured in `wrangler.toml` as static assets served by Cloudflare Workers. It needs no Worker application script, database, or bindings.

For a local deployment, `npm run deploy` invokes Wrangler, and the `[build]` configuration runs `npm run build` before uploading `dist/`. For Cloudflare Workers Builds connected to the repository, set the build command to `npm run build` and the production branch to `main`. Workers Builds ignores the local `[build]` command, so without a configured build command the `dist/` directory will not exist. The `[previews]` block supports preview deployments from non-production branches.

## Project layout

- `src/main.ts` and `index.html` — app UI and event wiring.
- `src/map/` and `src/worker/gen.worker.ts` — canvas rendering, navigation, tile caching, and background generation.
- `src/data/` — supported versions, biomes, structures, and the in-app changelog.
- `src/storage.ts`, `src/seed.ts`, and `src/portal.ts` — browser saved data, seed parsing, and portal coordinate conversion.
- `wasm/wrapper.c`, `vendor/cubiomes/`, and `public/wasm/` — native generation wrapper, vendored generator, and compiled module.
- `tests/` — unit tests and checks that run the real WASM generator.
