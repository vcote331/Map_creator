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

1. **Download `MapCreatorKit.unitypackage`** from this repo — click the file above (or in the
   `Code` tab), then the **Download raw file** button. (No account needed to download.)
2. **Create a new, empty Unity 6 project** (or use one you already have going): open Unity Hub →
   **New Project** → pick the **3D (URP)** template → name it whatever you like.
3. **Import the kit**: with your project open, go to the top menu **Assets > Import Package >
   Custom Package…**. A file browser opens — navigate to wherever you downloaded
   `MapCreatorKit.unitypackage` in step 1 and select it. A window listing all the kit's files
   pops up with everything checked — click **Import** in the bottom-right to bring them in.
4. **Add ProBuilder and AI Navigation**, if they aren't already in your project: top menu
   **Window > Package Manager**, in that window switch the dropdown at the top-left from "In
   Project" to **Unity Registry**, search "ProBuilder", select it, click **Install** (bottom-right
   of the package's page). Repeat the same for "AI Navigation".

Once installed, let the Editor finish compiling (a spinner or progress bar in the bottom-right
corner) before doing anything else — this can take a minute or two the first time.

## Building your map

1. **New scene.** Create an empty GameObject as your map's root, with two empty children inside
   it named `Props` and `LootSpawns` (both stay empty for now).
2. **Block out your level with ProBuilder** (`Tools > ProBuilder`, or the New Shape tool on the
   toolbar). This is the real level-design work — take your time, get a feel for hiding density
   and how a hunter/seeker chase would flow through the space before worrying about how it looks.
   - Every piece players can walk on or bump into needs a **Mesh Collider**.
   - Mark finished, non-moving pieces **Static** (top-right of the Inspector).
   - **If a shape looks solid pink**: that's normal, not broken — ProBuilder's default material
     for new shapes doesn't work with this game's render pipeline (URP). Fix: in the Project
     window, right-click → **Create > Material** (it'll automatically use the correct shader),
     then select your pink object(s) in the **Hierarchy** (the panel listing every object in your
     scene, usually on the left) and drag the new material onto them in the Scene view.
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
6. **Bake a NavMesh** — the game's bot players need this to move around. Do it last, after your
   layout is final, and re-bake if you change the level later:
   - In the Hierarchy, right-click → **Create Empty**, name it `NavMeshSurfaceHost`.
   - With it selected, in the Inspector click **Add Component**, search "Nav Mesh Surface", add it.
   - On that component, change **Collect Objects** to **All**.
   - Confirm your walkable geometry (floor, walls, etc.) is marked **Static** (top-right of the
     Inspector when selected) — the NavMesh bake only picks up Static objects.
   - Click **Bake** at the bottom of the NavMesh Surface component. A blue overlay should appear
     over your walkable floor in the Scene view.

Nothing here is expensive to redo — keep iterating on layout, prop density, and marker placement
as much as you want before exporting.

## Exporting your map

No handoff needed — export a self-contained map file right from your own project:

1. Open **Chameleon > Map Kit > Export Map Bundle**.
2. Fill in **Map Id** (must exactly match your scene's file name), **Display Name** (what players
   see in the game's map list), **Author**, and **Version**.
3. **Output Folder** is just a staging spot for the export — it defaults to a `MapExport` folder
   next to your project and can be anywhere convenient. It is **not** where the game looks for
   maps (see step 6 below) — you'll move the result there yourself in a moment.
4. Fix anything the tool flags — it checks your scene is saved, marker counts, Unity version
   (blocks by default on a mismatch — this is the #1 cause of a bundle that won't load), a baked
   NavMesh, URP, and that nothing outside the kit's own components snuck into the scene (those
   would show up as missing scripts in the game).
5. Click **Build Map Bundle**. Inside your chosen Output Folder you'll now have:
   ```
   <Output Folder>/Maps/<MapId>/
       <mapid>.chameleonmap
       map.json
   ```
   That whole `<MapId>` folder (both files together) is your map — the two-step
   "Output Folder → then the actual game" is easy to miss the first time, so to be explicit:
   **this step alone does not put your map anywhere the game can see it yet.**
6. **Copy that `<MapId>` folder into the game's own `Maps` folder** — i.e. drag/copy
   `<Output Folder>/Maps/<MapId>/` so it becomes `<game folder>/Maps/<MapId>/`. Do this on your
   own machine to host it, and on any friend's machine that wants to join a lobby using it. Once
   it's there, the game finds it automatically — nothing to register, nothing to send to anyone.

Your map then shows up in the Host Lobby's map list by its Display Name — nothing about it works
differently from a map built directly in the main project. Right now this distribution step is
manual (you place the folder yourself); automatic Steam Workshop upload/download is planned for
later but isn't built yet.

## Questions

Reach out to whoever sent you this kit if anything above doesn't make sense.
