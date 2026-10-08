# Generation and Accuracy

## How maps are generated

The browser loads `public/wasm/cubiomes.wasm`, compiled from the vendored cubiomes C library plus the project wrapper in `wasm/wrapper.c`. Browser Web Workers generate biome tiles and search for structures independently, so structure searches do not block tile generation. Results are drawn on a pannable and zoomable canvas; no seed needs to be sent to an application server.

The map displays sampled surface biomes. For Java 1.18 and newer, the generator samples above the build limit to avoid showing cave biomes beneath land; cave biomes are not included in the biome filter.

## Java

Java maps use cubiomes for biome generation, structure placement, spawn, and strongholds. The version selector includes releases from 1.7 through 1.21 (Winter Drop), with listed intermediate versions. Structure markers are limited to the structure types supported by the project and the selected Minecraft version.

## Bedrock

Bedrock support combines matching Java Overworld biome generation with Bedrock-specific structure placement where implemented:

- Since 1.18, Bedrock Overworld biomes use the matching Java generator and the full 64-bit seed.
- The wrapper implements Bedrock placement and biome checks for structures including villages, temples, monuments, outposts, mansions, shipwrecks, ancient cities, fortresses, and bastions. Structure constants follow the open-source Bedrock finders documented in the wrapper and project README.
- Trail ruins and trial chambers use Java placement, as Bedrock does.
- Bedrock Nether and End biomes use the low 32 bits of the seed, but their generators differ from Java. These maps are approximate.
- Spawn, strongholds, desert wells, End gateways, and End islands use Java positions because Bedrock-specific data is unavailable; the applicable structures are marked **≈** in the filter list.
- The fortress-versus-bastion choice within Nether regions is inferred from the known 1-in-3 / 2-in-3 split and has not been verified in-game.

For the latest implementation details and ground-truth tests, see `wasm/wrapper.c` and `tests/bedrock.test.ts` in the repository.
