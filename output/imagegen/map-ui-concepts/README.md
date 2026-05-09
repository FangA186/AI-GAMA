# Map UI Concept Boards

These concept boards explore the map screen for the Godot multi-NPC autonomy prototype. Each board keeps the same functional layout: a left NPC living index, central town map, right NPC inspector, weather/economy overlays, and a bottom world timeline.

## Generated concepts

1. `01-pixel-map-ui.svg` — Pixel/cozy 2D HUD direction for a readable prototype-first style.
2. `02-european-painted-map-ui.svg` — Warm European painted village UI with medieval-fantasy framing.
3. `03-parchment-cartographer-map-ui.svg` — Old-world parchment/cartographer UI for observer/director play.
4. `04-nordic-minimal-map-ui.svg` — Clean Nordic/minimal management-sim UI for dense simulation information.
5. `05-noir-detective-map-ui.svg` — Dark noir evidence-map UI for rumors, conflict, memories, and investigations.
6. `06-isometric-modern-map-ui.svg` — Colorful modern/isometric European management-sim UI direction.

## Shared UI components

- Left panel: NPC list with current behavior state.
- Center: town map with roads, buildings, water, POI markers, and weather/economy overlays.
- Right panel: selected NPC profile with job, rent pressure, relationship/trust, stress, and relevant memories.
- Bottom panel: world timeline for scheduled events, weather transitions, market changes, and social incidents.

## Note on image2 generation

The environment does not currently expose the built-in image generation tool, and `OPENAI_API_KEY` is not set for the image2 CLI fallback. These SVG boards are therefore locally generated concept images that can be opened directly in a browser or design tool, and can also be used as visual briefs for a later `gpt-image-2`/image2 rendering pass.
