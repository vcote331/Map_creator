# Map Creator Kit

This package lets you build a map for our game in your **own** Unity project — you don't need
access to the game's main codebase for any of this. When your map is finished, you export it as a
self-contained file right from your own project and drop it into the game's `Maps` folder — no
handoff, no sending anything back, no one else has to do anything to your map for it to work.

## What's in the kit

- **`DisguisableProp.cs`** — marks an object in the world as something a player can disguise
  themselves as (a core mechanic of the game).
- **`PropCatalog.cs`** — a data asset listing every disguisable prop type (mesh, material,
  collider shape).
- **`PropScatterWindow.cs`** — an in-editor tool for placing prop instances by Ctrl+Clicking in the
  Scene view.
- **`SpawnPointMarker.cs`** + three marker prefabs — placeholders you drop into your scene to mark
  where player spawns, loot spawns, and the drop-off zone should go. Just visual markers (colored
  spheres) — the game converts them into the real thing automatically the moment your map loads.
- **The Export Map Bundle tool** (`Chameleon > Map Kit > Export Map Bundle`) — packages your
  finished scene into a map file the game can load directly.

None of this depends on the game's networking code, so it imports cleanly into any Unity project.

## Requirements

- **Unity 6000.5.2f1 — this exact version.** Not just recommended: the export tool checks this and
  blocks exporting by default on a mismatch, since a bundle built in a different Unity version is
  the single most common reason it fails to load. Install via Unity Hub if needed.
- **ProBuilder** — free, not included in this package. Add it yourself via
  `Window > Package Manager > Unity Registry > ProBuilder`.
- **AI Navigation** — free, not included either. Add it via
  `Window > Package Manager > Unity Registry > AI Navigation`. You need this to bake a NavMesh
  (see below) — bots on the game's side need it to move around your map.

## Getting started

1. Create a new, empty Unity 6 project (or use one you already have going).
2. Import `MapCreatorKit.unitypackage`: `Assets > Import Package > Custom Package`.
3. Add ProBuilder and AI Navigation from the Package Manager if they aren't already in your project.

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
6. **Bake a NavMesh** — `Window > AI > Navigation`, mark your walkable geometry Static, hit
   **Bake**. The game's bot players need this to move around; do it last, after your layout is
   final, and re-bake if you change the level later.

Nothing here is expensive to redo — keep iterating on layout, prop density, and marker placement
as much as you want before exporting.

## Exporting your map

No handoff needed — export a self-contained map file right from your own project:

1. Open **Chameleon > Map Kit > Export Map Bundle**.
2. Fill in **Map Id** (must exactly match your scene's file name), **Display Name** (what players
   see in the game's map list), **Author**, and **Version**.
3. Fix anything the tool flags — it checks your scene is saved, marker counts, Unity version
   (blocks by default on a mismatch — this is the #1 cause of a bundle that won't load), a baked
   NavMesh, URP, and that nothing outside the kit's own components snuck into the scene (those
   would show up as missing scripts in the game).
4. Click **Build Map Bundle**. You get a `Maps/<MapId>/` folder containing a `.chameleonmap` file
   and a `map.json` manifest.
5. **Copy that whole folder into the game's `Maps` folder** — on your own machine to host it, and
   on any friend's machine that wants to join a lobby using it. The game finds it automatically;
   there's nothing to register or send to anyone.

Your map then shows up in the Host Lobby's map list by its Display Name — nothing about it works
differently from a map built directly in the main project. Right now this distribution step is
manual (you place the folder yourself); automatic Steam Workshop upload/download is planned for
later but isn't built yet.

## Questions

Reach out to whoever sent you this kit if anything above doesn't make sense.
