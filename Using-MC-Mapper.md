# Using MC Mapper

## Generate a map

1. Enter a seed. Whole-number input is interpreted as a signed 64-bit seed; other text is converted with Java's `String.hashCode`, as in Minecraft.
2. Choose **Java** or **Bedrock**, a supported version, and **Overworld**, **Nether**, or **End**. Enable **Large biomes** when appropriate for the selected world.
3. Select **Generate**. The map is also shareable by URL: the current seed, edition, version, and dimension are stored in the query string.

Java version choices run from 1.7 through 1.21 (Winter Drop), including the specific releases listed in the version selector. Bedrock choices are 1.18, 1.20, and 1.21+.

## Explore the map

- Drag with a mouse or one finger to pan. Use the mouse wheel or two-finger pinch to zoom; the map zooms around the pointer or pinch midpoint.
- Use **+** and **−** for button zoom, enter X/Z in **Go** to jump to coordinates, or choose **Spawn** in the Overworld.
- The coordinate readout shows the map location under the pointer and its biome when that tile has loaded.
- Select a structure marker to see its coordinates and `/tp @s X ~ Z` command. When a saved seed is active, the marker can also be marked visited.
- The origin is marked with a cross and the generated Overworld spawn is shown in red.
- Structure searches are paused at very wide map scales; zoom in when the map says **Zoom in to see structures**.

## Filters

The **Structures** panel is grouped by dimension. Toggle structure types to show or hide them, and use **Hide visited** to hide structures already marked visited.

Open **Biome filter** to search the list and select biomes. Selected biomes remain in color while other biomes are dimmed; **Clear** removes the filter. The list contains surface biomes rather than cave biomes.

On narrow screens, open the sidebar with the menu button.

## Nether portal calculator

Enter X and Z on either side of the **Nether portal** calculator to fill the matching coordinates on the other side. Overworld coordinates are divided by 8 and rounded down (including negative coordinates); Nether coordinates are multiplied by 8. Y is unchanged in Minecraft.

**Use map center** fills the calculator from the current map center. **Show Overworld** and **Show Nether** navigate to the entered coordinates. Selecting an Overworld or Nether structure also offers its corresponding portal coordinates. These are coordinate conversions, not a guarantee of the exact portal chosen by the game: nearby existing portals can affect linking.
