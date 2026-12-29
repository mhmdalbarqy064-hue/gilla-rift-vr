# amilla (AMILLA VR)

High-adrenaline single-file **WebXR + Three.js** gorilla locomotion game with a grounded legless Gorilla Tag-style rig, deep layered excavation pits, momentum-preserving linked portals, 3D loading stage, interactive 3D lobby sanctuary with a live zero-overhead mirror wall, 5 interconnected worlds, articulated 2-bone IK arms, skins/accessories, Web Audio synthesis, haptics, and native Android touch controls.

## Live Demo
- **Play in Browser / Meta Quest 3S:** https://mhmdalbarqy064-hue.github.io/amilla/
- **Android APK Download:** https://mhmdalbarqy064-hue.github.io/amilla/amilla.apk

## Controls
- **Meta Quest 3S (`Enter VR`):** Physical dual-hand wall-slaps & vaults, thumbstick snap-turn (`30°/45°/60°`), haptic pulses.
- **Desktop Fallback (`Play Desktop` / Click canvas):**
  - `Mouse`: Pointer-lock look
  - `WASD`: Grounded knuckle-walk movement
  - `Space`: Jump (with coyote time & jump buffer)
  - `Q` / `LMB`: Left hand reach & slap
  - `E` / `RMB`: Right hand reach & slap
  - `Shift`: Slam-charge (1.85× excavation damage)
  - `V`: Flip 180° to inspect your avatar in the Mirror
  - `R`: Rescue tether pull
  - `1`–`5`: Quick switch worlds
  - `Tab` / `M`: Toggle Controls & Wardrobe drawer
- **Android / Touch (`amilla.apk`):**
  - Left joystick: Move
  - Drag right side: Look camera
  - `L` / `R` / `JUMP` / `SLAM` circular buttons

## Worlds
1. **Obsidian Core (Hub):** Sanctuary arena, ribbed arches, practice pit, surface lab, live mirror, 4 portals, 3D slap pedestals.
2. **Abyssal Pits:** 5-stratum vertical excavation shaft descending to `-48 m`.
3. **Cyber-Jungle Ruins:** Elevated canopy monoliths, frond crowns, glowing vines, summit crown.
4. **Zero-G Rift Arena:** `0.45×` gravity, orbital rings, paired momentum portals (`A↔B`, `C↔D`), spinning hazards.
5. **Lava Reactor Vault:** Tight wall-run corridor, moving piston slabs, warning beacons, rising magma floor.

## Architecture Documentation
- See [DESIGN_BIBLE.md](./DESIGN_BIBLE.md) for the complete architectural specification, physics equations, state machines, and Quest 3S performance budget.
