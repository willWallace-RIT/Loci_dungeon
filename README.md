method of the loci dungeon generator.


[runnable on itch.io page](https://linkowski.itch.io/locidungeon)

# VoxelPath

**VoxelPath** is a custom-built 3D dungeon and memory-node prototype designed around **directional memory**. Players build (or auto-generate) multi-floor dungeons where every turn opens into a room holding a generative 3D voxel landmark—a signpost linking a **Word Box**, **connected object(s)**, and a **description**. By replaying the dungeon over and over, players reinforce both the spatial route and the information anchored at each node.

> **Status:** Early browser-based prototype (`voxel_maze_client.html`). The full web platform and versioned save pipeline are still in progress.

## Design Intent

- **Spatial Memory Through Exploration:** Each turn in the maze corresponds to a distinct room and signpost, turning abstract facts or descriptions into memorable landmarks navigated by direction (8 planar headings + floor transitions).
- **QR-Sized Storage:** Instead of storing heavy 3D mesh files in the cloud, dungeons serialize into compact strings:
  - **Path string (`v1|D:R:N`):** Pipe-delimited corridor distances (`D`), directions (`R` from `0–7` for `N/NE/E/SE/S/SW/W/NW`, plus multi-floor stairwells), and node IDs (`N`).
  - **Landmark bitmap (`G16B2:<base64>`):** A `16×16` 2-bit (4-color) sprite packed into 64 bytes (~92 characters), inflated client-side via 2D distance-field extrusion into a clickable 3D voxel mesh.
- **Replayable Runs:** Every visit from Floor 1 resets the party's run loadout (`Lv 1`, `EXP`, `Potions`, and starter weapon). Defeating the **Boss End Node** is the primary completion goal, while **reading signposts** awards bonus completion progress and audio-visual feedback.

## Current Prototype Features

- **Play Mode & View Mode:**
  - Third-person **Play Mode** with an articulated running character, behind-the-back chase camera, drag steering (rotates camera and runner together), and a context-sensitive **Jump / Read / Stairs / Boss** action button (`Space` or touch).
  - Free-orbit **View Mode** for inspecting dungeon layouts.
- **Y-Axis 2D Projection & Doom-Style Walls:**
  - Floors are projected top-down into a `512×512` walkable mask for smooth 360° raycast boundary physics—eliminating diagonal corner seams.
  - Procedural Doom-style perimeter walls with live texture switching (**Brick**, **Tech**, **Mossy**, **Obsidian**, or **Open**).
  - **4-tier stepped ray dithering** (`8×8 → 4×4 → 2×2 → Transparent`) along the camera-to-player ray so walls never obscure your view.
- **Dungeon Constructor:**
  - **Joystick-first workflow:** Aim and preview a collision-free tunnel before entering the node's **Word Box**, **Object(s)**, **Description**, and `16×16` bitmap.
  - **Backward SAT Auto-Pathing:** Fast and Long modes iterate backward from the newest candidate tunnel/node to avoid intersections while preserving existing nodes.
  - Supports **Turn Room Nodes**, **Stairs Up/Down** across floors, and explicit or auto-detected **Boss End Nodes**.
- **FF4-Style Side-View ATB Battle:**
  - Random encounters while walking plus floor-transition and Boss battles on a Virtua-style perspective tunnel stage with the room's 2D landmark behind it.
  - 4 classes (**Fighter**, **Knight**, **White Mage**, **Black Mage**), elemental magic, status effects (**Venom**, **Drowse**, **Scramble**), EXP scaling, and auto-equipped weapon drops.
  - Distinct healing rules: **Chakra** (`4 MP`, self-only), **Cure** (`14 MP`, targetable ally/self), and **Potion** (freely targetable ally/self).
- **Signpost Completion Signifier:**
  - Reading a new signpost triggers a two-note chime, a confirmation flash, and increments the dungeon's **Signposts read** progress counter alongside the Boss clear status.
- **Saves & Optional Firebase:**
  - No login required to play or export/import compact `.vpath.json` files locally.
  - Optional Web Crypto (`PBKDF2` + random 16-byte salt) login for **Firebase** cloud saves (`Auth`, `Firestore`, and `AI Logic`).

## Roadmap & Future Tracks

1. **Web-Based Platform & Backwards-Compatible Saves**
   - Build out the full hosted web platform.
   - Introduce explicit schema versioning and save migrations (`v1` → `v2+`) so iterative dungeon and feature updates never break older local or cloud saves.
2. **Replayability & Boss Progression**
   - Deepen the replay loop so players can run the same dungeon repeatedly to lock in both route memory and signpost recall.
   - Expand boss scaling, multi-run mastery tracking, and clearer end-of-run summaries.
3. **Signpost Completion Scoring**
   - Initial read-chime, flash banner, and `X/Y` counter are implemented in the prototype; next step is persisting best signpost completion scores per dungeon and adding optional recall/quiz checks at signposts.
4.  **working firebase support
## Running Locally

Open `voxel_maze_client.html` directly in a modern browser—it runs immediately in **Local Mode** with a preloaded 2-floor demo dungeon. To connect live cloud storage or AI bitmap generation, 


(eventually... **When WORKING** click **Firebase** in the top bar and paste your `firebaseConfig` JSON)

## LLM Prompt Constructor & Large-Scale Layout Format

The JSON structure and the Loci Dungeon HTML file are organized around a constructor format intended to expose node, floor, and layout data directly to an LLM prompt. The goal is to make generating larger sets of memory nodes—complete with floor assignments and spatial layouts—easier to assemble and attach to the program.

* **Purpose:** Streamlines scaling up memory node sets alongside floors and layouts so they integrate more easily with the application.
* **Starting Point Status:** Designed as an architectural starting point rather than a guaranteed plug-and-play solution out of the box; expect iteration as you test and refine prompt outputs.
