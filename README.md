# Map Creator Kit

This package lets you build a map for our game in your **own** Unity project — you don't need
access to the game's main codebase for any of this. When your map is finished, you export it and
send it back to us; we handle wiring it into the real game from there.

## What's in the kit

- **`DisguisableProp.cs`** — marks an object in the world as something a player can disguise
  themselves as (a core mechanic of the game).
- **`PropCatalog.cs`** — a data asset listing every disguisable prop type (mesh, material,
  collider shape).
- **`PropScatterWindow.cs`** — an in-editor tool for placing prop instances by Ctrl+Clicking in the
  Scene view.
- **`SpawnPointMarker.cs`** + three marker prefabs — placeholders you drop into your scene to mark
  where player spawns, loot spawns, and the drop-off zone should go. They're just visual markers
  (colored spheres) — we convert them into the real thing after you send your map back.

None of this depends on the game's networking code, so it imports cleanly into any Unity project.

## Requirements

- **Unity 6000.5.2f1** recommended (not required, but avoids Unity nagging about upgrading assets
  when your work gets imported into the main project later). Install via Unity Hub if needed.
- **ProBuilder** — free, not included in this package. Add it yourself via
  `Window > Package Manager > Unity Registry > ProBuilder`.

## Getting started

1. Create a new, empty Unity 6 project (or use one you already have going).
2. Import `MapCreatorKit.unitypackage`: `Assets > Import Package > Custom Package`.
3. Add ProBuilder from the Package Manager if it isn't already in your project.

## Building your map

1. **New scene.** Create an empty GameObject as your map's root, with two empty children inside
   it named `Props` and `LootSpawns` (both stay empty for now).
2. **Block out your level with ProBuilder** (`Tools > ProBuilder`, or the New Shape tool on the
   toolbar). This is the real level-design work — take your time, get a feel for hiding density
   and how a hunter/seeker chase would flow through the space before worrying about how it looks.
   - Every piece players can walk on or bump into needs a **Mesh Collider**.
   - Mark finished, non-moving pieces **Static** (top-right of the Inspector).
3. **Fill in `PropCatalog.asset`** with the prop types your map needs — for each entry, assign a
   mesh, a material, and a collider shape/size. (Or ask us for the real catalog if you'd rather
   place the actual props the game ships with.)
4. **Scatter props into your level**: open the Prop Scatter Tool from the menu (it may be listed
   under a game-specific menu path rather than its own name — look for "Prop Scatter Tool").
   Assign your `PropCatalog` and your `Props` container, pick a prop from the dropdown, then
   **Ctrl+Click** in the Scene view to place one. **Ctrl+Shift+Click** removes the nearest one.
   Turn on **Paint mode** to drag-place several at once.
5. **Place spawn markers** — drag these prefabs into your scene wherever you want each thing:
   - `SpawnMarker_LootSpawn` — one per loot spawn point. Aim for at least 9 unless told otherwise.
   - `SpawnMarker_PlayerStart` — one per player start position.
   - `SpawnMarker_DropZone` — **exactly one** per map. Resize it via its `Drop Zone Radius` field
     in the Inspector to match your intended drop-off area.

Nothing here is expensive to redo — keep iterating on layout, prop density, and marker placement
as much as you want before sending anything back.

## Sending your map back

Export your finished scene — `Assets > Export Package`, selecting the scene and anything it
references — and send us the resulting `.unitypackage`. If your map only uses this kit's assets
plus built-in Unity/ProBuilder geometry, exporting just the scene file is usually enough; mention
what you included when you send it.

We'll import it, run a converter that turns your markers into the real spawn/loot/drop-zone
system, bake pathfinding data, and register your map in the game. From that point your map works
exactly like one built directly in the main project — nothing about this process makes it a
lesser version.

## Questions

Reach out to whoever sent you this kit if anything above doesn't make sense.
