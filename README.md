# GILLA RIFT VR (Codename: Z-RIFT)

High-adrenaline single-file **WebXR + Three.js** gorilla locomotion game with deep layered excavation pits, momentum-preserving linked portals, 3D loading stage, interactive 3D lobby sanctuary with a live zero-overhead mirror wall, 5 interconnected worlds, articulated 2-bone IK gorilla rig with skins/accessories, `AssetManager` external asset hooks, Web Audio synthesis, haptics, and **Godot 4 OpenXR `.glb` export**.

## Live Demo
- **Play in Browser / Meta Quest 3S:** https://mhmdalbarqy064-hue.github.io/gilla-rift-vr/

## Controls
- **Meta Quest 3S (`Enter VR`):** Physical dual-hand wall-slaps & vaults, thumbstick snap-turn (`30°/45°/60°`), haptic pulses.
- **Desktop Fallback (`Play Desktop` / Click canvas):**
  - `Mouse`: Pointer-lock look
  - `WASD`: Rig movement
  - `Space`: Jump
  - `Q` / `LMB`: Left hand reach & push
  - `E` / `RMB`: Right hand reach & push
  - `Shift`: Slam-charge (1.85× excavation damage)
  - `R`: Rescue tether pull
  - `1`–`5`: Quick switch worlds
  - `Tab` / `M`: Toggle Controls, Wardrobe & GLB Exporter drawer

## Documentation
- Full architectural specification, equations, state machines, and Quest 3S budget: [DESIGN_BIBLE.md](./DESIGN_BIBLE.md)

## Godot 4 OpenXR Import Guide
1. Open the **Controls** drawer (`Tab`) or slap the Lobby **COMFORT & GLB** pedestal to download:
   - `gilla_rift_world.glb` (Active World)
   - `gilla_rift_lobby.glb` (Obsidian Core Hub)
   - `gilla_gorilla_avatar.glb` (Gorilla Rig + Active Skin & Accessories)
2. Drop the `.glb` files into your Godot 4 project `res://assets/gilla_rift/`.
3. **Node naming conventions:**
   - `StaticCol_*` → Enable collision mesh generation (or run an EditorScript to append `-col`).
   - `Portal_*` → Convert to `Area3D` triggers using `userData.targetPortalId` / `targetWorldId`.
   - `Excavate_*` → Attach destructible HP script (stages `100% → 60% → 25% → 0%`).
   - `Shard_*` → Collectible `Area3D` pickups.
   - `Rig_*` → Ready for IK/OpenXR hand-target attachment.
4. Custom GLSL materials are automatically normalized to `MeshStandardMaterial` during export so Godot imports them cleanly.

## External Asset Swap Guide (`AssetManager`)
Open `index.html` and fill any entry in `EXTERNAL_ASSETS_CONFIG`:
- `models`: `.glb`/`.gltf` URLs for avatar, hub, worlds, shards, portals.
- `textures`: PBR maps (`albedo`, `normal`, `roughness`, `emissive`) per surface (`obsidian`, `riftIce`, `magmaCrust`, `energyPad`).
- `audio`: `.mp3`/`.wav` URLs overriding synthesized Web Audio SFX (`slapRock`, `slapIce`, `slapMagma`, `energyPad`, `digCrack`, `digBreak`, `portalWarp`, `shardChime`, `buttonClick`, `tagAlert`).

Any `null` or unreachable URL gracefully falls back to procedural PBR textures and Web Audio API synthesis.
