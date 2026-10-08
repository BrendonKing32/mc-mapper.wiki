# MC Mapper

MC Mapper generates interactive Minecraft biome maps and structure locations from a world seed. It supports Java and Bedrock seed input, the Overworld, Nether, and End, and runs generation locally in your browser.

## Wiki

- [[Using MC Mapper]] — generate a map, navigate it, filter biomes and structures, and calculate portal coordinates.
- [[Saved Seeds and Pins]] — save seed notes, track visited structures, place pins, and move saved data between browsers.
- [[Generation and Accuracy]] — supported versions, the generation pipeline, and edition-specific limitations.
- [[Development and Deployment]] — run tests and builds, rebuild the WASM module, and deploy the static site.

## At a glance

- Enter a numeric seed or text seed, then choose an edition, version, and dimension.
- Pan and zoom the map to explore biome colors; markers show structures that pass the generator's placement and biome checks.
- Filter structures and surface biomes, jump to coordinates or spawn, and inspect a marker for coordinates and a `/tp` command.
- Saved seeds, notes, visited structures, and pins stay in the current browser unless you export them.

## Project

The application is a TypeScript/Vite static site. World generation uses vendored [cubiomes](https://github.com/Cubitect/cubiomes), compiled to WebAssembly and run in browser Web Workers. The site is configured for Cloudflare Workers static assets; it does not use an application server or database.

For repository setup and further technical details, see the [project README](https://github.com/BrendonKing32/mc-mapper#readme).
