# Saved Seeds and Pins

## Browser-only storage

Select **Save seed** to keep the current seed, edition, version, and dimension in this browser. Saved data is stored in `localStorage`; MC Mapper has no server-side seed account or cross-device sync. If browser storage is unavailable or full, the sidebar reports that saving failed.

Use **Export** to download the saved seeds as `mc-mapper-seeds.json`. **Import** merges a JSON export into the current browser and skips records whose IDs already exist. Export files are also the way to back up or transfer seeds to another browser or device.

## Notes and visited structures

Notes and visited markers are attached to a saved seed and shared across its dimensions. Notes save as you type. Select a structure, then choose **Mark visited**; enable **Hide visited** to remove visited markers from the map. The visited count appears with the saved seed, and both notes and visited markers are included in exports.

## Pins

Pins require a saved seed. Select the 📍 button and tap or click the map to place one; right-clicking the map also starts pin placement. Give the pin a name when prompted. A pin records its X/Z block coordinates and dimension.

Select a pin to see its coordinates and `/tp @s X ~ Z` command, view its portal coordinates when applicable, or rename and remove it. The **Pins** list can jump to any pin, switching dimensions when necessary. Pins are included in seed exports.
