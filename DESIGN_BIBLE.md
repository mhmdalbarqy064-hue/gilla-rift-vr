# AMILLA VR (Codename: AMILLA) — Master Architectural Design Bible

> **Document Class:** Production Single-Run Specification & Engineering Reference  
> **Runtime Targets:** Meta Quest 3S (`immersive-vr`, WebXR, 72/90 Hz) + Desktop Fallback (Pointer-Lock, `WASD` + `Q`/`E` / Mouse Hands)  
> **Export Target:** Godot 4.x OpenXR via `GLTFExporter` (`.glb`)  
> **Aesthetic Direction:** Obsidian & charcoal subterranean monoliths accented with high-contrast neon red (`#ff2244`), electric orange (`#ff6a00`), and emerald green (`#00f59b`).

---

## 1. Core Identity, Loop & Design Pillars

| Attribute | Specification |
| --- | --- |
| **Title** | AMILLA VR (`AMILLA`) |
| **Genre** | VR Kinetic Locomotion / Vertical Excavation / Portal Tag |
| **Fantasy** | Primal gorilla arm-driven agility fused with unstable subterranean rift engineering |
| **Primary Verbs** | Slap, Vault, Grip-Slide, Excavate, Warp, Harvest, Evade, Customize, Export |

### Core Gameplay Loop

```mermaid
flowchart LR
    A["3D Loading Core"] --> B["Obsidian Core Hub (Lobby)"]
    B --> C["Equip Skin / Accessories / Comfort"]
    B --> D["Enter World Portal (5 Stages)"]
    D --> E["Dual-Hand Push, Wall-Slap & Pit-Vault"]
    E --> F["Excavate Stratified Crusts (100→60→25→0%)"]
    F --> G["Harvest Rift Shards & Void Cores"]
    G --> H["Traverse Momentum-Preserving Portals"]
    H --> I["Clear Hazards / Survive Rift Stalker Tag"]
    I --> J["Unlock Skins & Export GLB to Godot"]
    J --> B
```

### Design Pillars

1. **Tactile Arm Authority:** Zero thumbstick-walk dependency in VR. All kinetic energy originates from physical hand-to-surface contact, friction coefficients, release velocity windows, and momentum conservation.
2. **Vertical Drama:** Deep excavation shafts are vertical playgrounds—never passive death pits. Every stratum offers destructible ledges, ore/shard veins, updraft vents, and escape rifts.
3. **Zero-Menu Immersion:** Loading, lobby navigation, stage selection, avatar inspection, comfort settings, and `.glb` export exist as physical 3D slap-buttons, pedestals, and mirrors inside the arena.
4. **Engine Portability:** Strict node-naming hierarchy (`StaticCol_`, `Portal_`, `Excavate_`, `Shard_`, `Rig_`) and material normalization prior to `GLTFExporter` serialization guarantee clean Godot 4 OpenXR import.

### Game Mode State Machine

```mermaid
stateDiagram-v2
    [*] --> LOADING
    LOADING --> LOBBY : Assets/Shaders/Rig Ready (Fade Out)
    LOBBY --> WORLD_ACTIVE : Slap Play / Enter Stage Portal
    WORLD_ACTIVE --> TAG_ROUND : Activate Rift Tag Pedestal
    TAG_ROUND --> WORLD_ACTIVE : Round Timer Clear / Reset
    WORLD_ACTIVE --> RESCUE_TETHER : Below Rescue Plane / Tether Trigger
    RESCUE_TETHER --> WORLD_ACTIVE : Teleport to Checkpoint Totem
    WORLD_ACTIVE --> LOBBY : Emergency Return Portal
```

- **Mode `FREE_RIFT`:** Exploration, excavation, shard collection, speedrun chaining.
- **Mode `RIFT_TAG` (Multiplayer-Ready Solo Simulation):** Spawns an autonomous Apex Stalker drone/entity that pursues the player across platforms using vertical velocity steering. When tagged (`dist < 1.35 m`), player enters `INFECTED` state (red visor flash + pulse audio) until hitting a clean purification portal or resetting the round. Hook points (`onNetworkStateTick(snapshot)`) mirror the exact transform payload (`rigPos`, `headQuat`, `leftHandPos`, `rightHandPos`, `skinId`, `accState`) needed for WebRTC/WebSocket multiplayer.

---

## 2. Gorilla Locomotion, Physics & Edge Cases

### 2.1 Fixed-Timestep Accumulator

- **Physics step:** `FIXED_DT = 1 / 90` (`0.011111 s`) matching Quest 3S native 90 Hz refresh.
- **Frame clamping:** `rawDt = Math.min((now - prev) * 0.001, 0.033)` prevents spiral-of-death stalls on tab switch or shader compilation hitches.
- **Accumulator loop:**
  ```text
  accumulator += rawDt
  substeps = 0
  while accumulator >= FIXED_DT and substeps < 4:
      stepPhysics(FIXED_DT)
      accumulator -= FIXED_DT
      substeps += 1
  ```
- **Code hook:** `PhysicsEngine.step(dt)` and `PhysicsEngine.fixedUpdate(FIXED_DT)`.

### 2.2 Dual-Hand Anchor & Impulse Model

Each hand (`leftHand`, `rightHand`) tracks:
- `worldPos` (from WebXR controller `matrixWorld` or desktop virtual offset relative to camera).
- `prevWorldPos` & `worldVel = (worldPos - prevWorldPos) / FIXED_DT`.
- `velHistory`: ring buffer of size `5` storing recent velocity vectors (zero GC allocation).
- `anchored: boolean`, `anchorWorldPos: Vector3`, `anchorNormal: Vector3`, `anchorMat: SurfaceProfile`, `anchorCollider: Collider`.
- `contactRadius = 0.115 m` (slightly generous palm/knuckle envelope for crisp wall catches).

#### Contact Acquisition (Anchor Start)
When unanchored, test sphere `(worldPos, contactRadius)` against all active colliders (static AABBs, moving slabs, vertical cylinders, active excavatable plates). If `penetration > 0`:
1. Store `anchorWorldPos = closestPointOnSurface`, `anchorNormal = n`, `anchorMat = collider.material`.
2. If collider is `ENERGY_PAD`: verify `now - hand.lastPadTime > padCooldown (0.35 s)`. Apply immediate directional launch vector `vRig = pad.launchDir * pad.launchSpeed`, play pad chime + heavy haptic pulse `(1.0, 120 ms)`, and do **not** stick-anchor.
3. If collider is `MAGMA_CRUST`: apply instant repulsive bounce impulse `vRig += n * mat.bounceImpulse (9.5 m/s) + UP * 3.5`, spawn ember burst, trigger heat warning flash + haptic buzz `(0.85, 95 ms)`.
4. If collider is `ExcavateNode`: compute impact speed `s = max(|worldVel|, |rigVel|)`. If `s >= digSpeedThreshold (2.2 m/s)` or slam-charged (`Shift` in desktop / fast downward strike), route damage to `ExcavationSystem.hitNode(node, s, worldPos)`.
5. Otherwise acquire grip anchor: compute slap impulse proportional to normal approach speed, trigger surface-matched slap audio + micro-haptic `(clamp(impact / 9, 0.12, 0.85), 35 ms)`.

#### While Anchored (Constraint & Tangent Slide)
Given hand displacement relative to rig space `dHand = hand.worldPos - hand.prevLocalInWorld`:
- Compute target rig displacement opposite to hand push:
  $$\Delta \mathbf{p}_{\text{rig}} = -(\mathbf{p}_{\text{hand}} - \mathbf{p}_{\text{anchor}})$$
- Split into normal (anti-penetration/push-off) and tangent (grip/slide) components along $\hat{\mathbf{n}}$:
  $$d_n = \Delta \mathbf{p}_{\text{rig}} \cdot \hat{\mathbf{n}}, \qquad \mathbf{d}_t = \Delta \mathbf{p}_{\text{rig}} - d_n \hat{\mathbf{n}}$$
- Apply grip-scaled correction:
  $$\mathbf{p}_{\text{rig}} \leftarrow \mathbf{p}_{\text{rig}} + \hat{\mathbf{n}}\, d_n + \mathbf{d}_t \cdot \text{clamp}(\mu_{\text{grip}}, 0.08, 1.0)$$
- Blend velocity feedback into rig velocity for snappy wall-vaulting:
  $$\mathbf{v}_{\text{rig}} = \text{lerp}(\mathbf{v}_{\text{rig}}, \mathbf{v}_{\text{rig}} + \frac{\Delta \mathbf{p}_{\text{corr}}}{\Delta t}, 0.55)$$
- **Auto-release condition:** release if hand moves away from `anchorWorldPos` past `releaseDist (0.28 m)` OR surface normal separates (`dot(handVel, n) > 1.8 && dist > 0.16`).

#### On Release (Windowed Launch Impulse)
Compute average of the last 5 hand velocity samples:
$$\bar{\mathbf{v}}_{\text{hand}} = \frac{1}{5} \sum_{k=0}^{4} \mathbf{v}_{\text{hist}}[k]$$
If hand was pushing against the surface (`dot(-vBar, n) > 0.45`):
$$\mathbf{v}_{\text{launch}} = -\bar{\mathbf{v}}_{\text{hand}} \cdot M_{\text{jump}} \cdot \text{mat.boostScale}$$
$$\mathbf{v}_{\text{rig}} = \text{clampLen}(\mathbf{v}_{\text{launch}}, v_{\max})$$
where:
- `jumpMultiplier` ($M_{\text{jump}}$) = `1.22` (tunable via comfort/physics preset).
- `maxSpeed` ($v_{\max}$) = `19.5 m/s` (desktop/VR parity cap prevents tunneling).
- If speed exceeds `11.5 m/s`, activate speed-streak particle ribbons and subtle radial airflow whoosh.

### 2.3 Surface Material Profiles (`SURFACE_PROFILES`)

| Profile ID | Grip ($\mu_{\text{grip}}$) | Friction (Slide) | Restitution | Slap Pitch (Hz) | Bounce / Special | Visual Cue |
| --- | --- | --- | --- | --- | --- | --- |
| `OBSIDIAN_ROCK` | `0.94` | `0.92` | `0.08` | `120–165` | High grip, crisp slap | Matte basalt `#1a1d24`, subtle specular cracks |
| `RIFT_ICE_SLIME` | `0.18` | `0.06` | `0.12` | `320–480` | Long momentum carry, streak VFX | Glossy emerald/teal translucent sheen `#00f59b` |
| `MAGMA_CRUST` | `0.70` | `0.65` | `0.65` | `95–130` | Upward bounce `9.5 m/s`, ember burst, heat vignette | Charred stone + glowing orange fissures `#ff6a00` |
| `ENERGY_PAD` | `0.0` | `0.0` | `1.0` | `520–880` | Fixed directional launch `15–20 m/s`, `0.35 s` cooldown | Pulsing ring chevrons `#ff2244` / `#00f59b` |

### 2.4 Stance, Collision Safety & Edge Cases

- **Dynamic Crouch / Low Stance:** Measure headset height `h = headPos.y - floorY`. Compute stance factor `c = clamp((h - 0.85) / 0.80, 0.0, 1.0)`. Scale torso compression, knee bend, and eye capsule height dynamically (`minRadius = 0.28 m`, `maxHeight = 1.65 m`).
- **Swept / Iterative Depenetration:** Run `3` solver iterations per fixed tick against all nearby AABBs and cylinder pillars using minimum translation vector (MTV). If penetration depth exceeds `0.001 m`, push rig out along MTV and strip only inward normal velocity component (`v -= n * min(0, dot(v, n))`) to preserve wall-slide momentum.
- **Anti-Tunneling:** Sub-step motion when `|vRig| * FIXED_DT > 0.25 m` (split into 2 half-steps).
- **Failure Modes & Recovery:**
  - *Stuck inside collapsing slab:* `maxDepth > 0.35 m` triggers immediate upward ejection toward last valid `safeCheckpointPos`.
  - *Double-trigger on Energy Pad:* Per-hand and per-rig `0.35 s` cooldown guard.
  - *Infinite portal bounce:* Per-player `portalCooldown = 0.65 s` + minimum exit clearance offset (`0.95 m` along exit normal).
  - *Desktop pointer-lock lost:* Zero movement keys smoothly and keep physics running safely without camera snapping.
- **Anti-Sickness Controls:**
  - Snap turn: `30°` / `45°` / `60°` selectable on Hub comfort pedestal (smooth turn disabled by default for Quest comfort).
  - Dynamic fall-speed / impact vignette (GLSL/CSS radial darkening proportional to `clamp((|vRig| - 9) / 10, 0, 0.65)` when enabled).
  - Horizon lock strictly enforced (only yaw rotates rig; pitch/roll remain camera-native in VR).

---

## 3. Deep Layered Excavation Pits (الحفر الطبقية)

### 3.1 Stratified Shaft Architecture (`abyssal_pits`)

| Stratum | Depth (`Y` Range) | Theme & Color Accent | Primary Mechanics | Rewards / Hazards |
| --- | --- | --- | --- | --- |
| **1. Upper Rim** | `0 m` to `-4 m` | Obsidian Ring / Emerald `#00f59b` | Staging ledges, entry portal, rescue totem | Starter Rift Shards (`+1`), practice crust plates |
| **2. Fracture Shelf** | `-4 m` to `-14 m` | Cracked Basalt / Orange `#ff6a00` | Tight opposing wall-slap chutes, excavatable seal plates | Mid-tier Shard clusters (`+2`), side alcoves, shortcut ledges |
| **3. Crystal Cavern** | `-14 m` to `-26 m` | Slime-Ice & Emerald `#00f59b` | Slippery bank slides, crumbling bridges, crystal veins | High-value Shard veins (`+3`), horizontal speed-ring portal |
| **4. Magma Floor** | `-26 m` to `-38 m` | Scorched Magma / Red `#ff2244` | Repulsive `MAGMA_CRUST` pads, updraft thermal geysers | Updraft launches (`+14 m/s`), hazard bounce zones |
| **5. Void Core** | `-38 m` to `-48 m` | Abyssal Monolith / Dual Neon | Heavy-HP core shield plates surrounding the Void Core | Void Core artifact (`+10` Shards) + Return Rift Portal |

### 3.2 Destructible / Excavatable Node State Machine

- Each `ExcavateNode` holds: `maxHp`, `hp`, `stage (0..3)`, `respawnTimer (24 s)`, `shardDrop`, `layerIndex`.
- **HP Damage Formula:**
  $$\text{dmg} = \text{clamp}\left(18 + (v_{\text{impact}} - 1.8) \cdot 16,\ 12,\ 75\right) \times (\text{slamCharged} ? 1.8 : 1.0)$$
- **Crack Stages:**
  - `stage 0` (`100%–61%`): Solid crust mesh, faint fissure glow.
  - `stage 1` (`60%–26%`): Fractured emissive seams intensify, slight micro-shake (`0.025 m`), dust puff.
  - `stage 2` (`25%–1%`): Heavy orange/red warning pulse, fractured scale wobble, urgent crack audio.
  - `stage 3` (`0%`): Shatters! Collider disabled, pooled stone debris burst (14 particles), bonus Rift Shards spawned, heavy controller haptic `(0.95, 110 ms)`, low crunch + crystalline pop.
- **Rescue & Reset Totem:**
  - A glowing emerald Rescue Totem at the Upper Rim (`R` key on desktop or slap the wrist/hub reset button) tethers the player back to the last safe stratum checkpoint if trapped beneath sealed rock. Falling past `Y < -56 m` auto-tethers smoothly.

---

## 4. Portal Topology & Momentum Preservation

### 4.1 Portal Pair Graph

- `hub_to_pits` ↔ `pits_return` (Emerald/Orange)
- `hub_to_jungle` ↔ `jungle_return` (Emerald)
- `hub_to_zerog` ↔ `zerog_return` (Orange/Red)
- `hub_to_lava` ↔ `lava_return` (Neon Red)
- Intra-stage momentum pairs in Zero-G Rift Arena: `zerog_A` ↔ `zerog_B`, `zerog_C` ↔ `zerog_D`.
- Abyssal Pits escape shortcut: `pits_core_exit` → `hub_arrival`.

### 4.2 Exact Basis Transformation Math

Let entry portal $A$ have world position $\mathbf{p}_A$ and orientation quaternion $\mathbf{q}_A$ (local $+Z$ pointing outward from the portal face). Let exit portal $B$ have $(\mathbf{p}_B, \mathbf{q}_B)$.

Define the $180^\circ$ yaw flip around local $+Y$: $\mathbf{q}_{\text{flip}} = \text{quatFromAxisAngle}(\hat{\mathbf{y}}, \pi)$.

The transfer rotation from portal $A$'s frame to portal $B$'s outward frame is:
$$\mathbf{q}_{\Delta} = \mathbf{q}_B \cdot \mathbf{q}_{\text{flip}} \cdot \mathbf{q}_A^{-1}$$

When player crosses $A$'s aperture plane (`distInFront < 0.72 m && |localX| < width/2 && |localY| < height/2`) while `portalCooldown <= 0`:
1. **Relative offset:** $\mathbf{r}_A = \mathbf{p}_{\text{rig}} - \mathbf{p}_A$, rotated by $\mathbf{q}_{\Delta}$ and clamped inside exit frame.
2. **Exit world position:**
   $$\mathbf{p}_{\text{out}} = \mathbf{p}_B + (\mathbf{q}_{\Delta} \cdot \mathbf{r}_A) + \mathbf{n}_B \cdot d_{\text{clear}}$$
   with clearance $d_{\text{clear}} = 1.05\text{ m}$ to prevent re-triggering.
3. **Momentum-preserving velocity transform:**
   $$\mathbf{v}_{\text{out}} = \mathbf{q}_{\Delta} \cdot \mathbf{v}_{\text{rig}}$$
   Enforce minimum outward velocity along exit normal $\mathbf{n}_B$:
   $$v_n = \mathbf{v}_{\text{out}} \cdot \mathbf{n}_B; \quad \text{if } v_n < v_{\text{minExit}} (5.8\text{ m/s}):\ \mathbf{v}_{\text{out}} \leftarrow \mathbf{v}_{\text{out}} + \mathbf{n}_B (v_{\text{minExit}} - v_n)$$
4. **Yaw alignment:** Apply horizontal yaw delta $\Delta \psi$ from $\mathbf{q}_\Delta$ to rig yaw so forward gaze matches exit direction without inducing roll/pitch sickness.
5. **Cooldown & Juice:** Set `portalCooldown = 0.65 s`, fire stereo warp sweep audio, radial flash vignette, swirl particle ring, and dual-controller pulse `(0.8, 90 ms)`.

### 4.3 Custom GLSL Vortex Shader

Driven by uniforms: `uTime`, `uColorA`, `uColorB`, `uIntensity`:
- Polar coordinate swirl: `angle += swirl * (1.0 - r) + uTime * 2.4`
- Dual-octave angular energy arms + radial core glow + Fresnel/edge fade ring.
- Companion **rim energy torus** + **directional arrival chevron** pointing along exit $+Z$ so momentum vector is visually readable before entry.

---

## 5. Full 3D Loading Screen & Interactive Lobby Sanctuary

### 5.1 3D Loading Screen (`LoadingStage`)

Lives strictly inside WebGL 3D space (works identically on desktop and inside WebXR headsets):
- Dark obsidian void with subtle horizon fog (`#06070a`).
- Rotating central polyhedral Rift Core with custom GLSL emissive energy veins.
- Segmented 3D progress arc (`12` glowing arc blocks lighting sequentially in emerald → orange → neon red).
- High-contrast 3D canvas sprite displaying live stage text:
  1. `Shaders` — Compile custom GLSL vortex, core, magma & holo shaders
  2. `Colliders` — Generate procedural PBR maps & world collision volumes
  3. `Audio` — Initialize Web Audio API synthesis graph & fallback buffers
  4. `Portals` — Link cross-stage & intra-stage rift matrices
  5. `Rig` — Assemble articulated Gorilla IK rig & mirror double
- Smooth alpha/scale dissolve transitioning straight into the **Obsidian Core Hub**.

### 5.2 3D Lobby Sanctuary (`obsidian_core`)

An enclosed octagonal obsidian vault (`24 m × 24 m × 14 m`):
- **Practice Climbing Wall & Pillars:** Obsidian rock + Slime-Ice test strip + Magma bounce pad + Energy launch pad.
- **Practice Excavation Pit:** Miniature sunken shaft with 4 destructible crust plates so players learn digging before entering Abyssal Pits.
- **Live Mirror Wall:** A zero-overhead stereoscopic mirror wall using a tinted obsidian glass shader and a **live Z-mirrored articulated Gorilla Avatar clone** updated directly from the player's rig pose/skin/accessories—runs at locked 90 Hz on Quest 3S with zero extra `WebGLRenderTarget` pass.
- **Physical 3D Slap-Button Pedestals:**
  - **Play / Enter Rift:** Launches straight into active world or Rift Tag mode.
  - **Stage Selector (5 Buttons):** Obsidian Core, Abyssal Pits, Cyber-Jungle Ruins, Zero-G Rift Arena, Lava Reactor Vault.
  - **Wardrobe Pedestal:** Cycles `SKINS_DB`, Visor, Crown/Horns, and Wrist Trail color.
  - **Comfort & Physics Pedestal:** Cycles Snap Turn (`30°`/`45°`/`60°`), Vignette (`ON`/`OFF`), Hand Glow (`ON`/`OFF`), Quality Preset (`LOW`/`MED`/`HIGH`).
  - **Export GLB Pedestal:** Triggers `amilla_world_*.glb`, `amilla_lobby_obsidian_core.glb`, and `amilla_gorilla_avatar.glb` downloads.
  - Each slap-button physically depresses on contact, changes LED bar color, plays tactile click audio, and fires a haptic tap.

---

## 6. Five Interconnected Worlds

| # | World ID | Gravity | Signature Architecture | Key Hazards / Mechanics | Exit / Goal |
| --- | --- | --- | --- | --- | --- |
| 1 | `obsidian_core` | `1.0×` (`-9.81`) | Octagonal sanctuary, mirror, pedestals, practice pit, portal ring | Zero hazards; surface lab (Rock/Ice/Magma/Pad) | 4 Stage Portals |
| 2 | `abyssal_pits` | `1.0×` | 5-stratum vertical shaft down to `-48 m` | Destructible crusts, crumbling ledges, updraft vents, Magma bounce floor | Void Core (`+10` Shards) + Exit Portal |
| 3 | `cyber_jungle` | `0.95×` | Elevated obsidian canopy beams, mossy neon vines/swing nodes, floating ruin arches | High-altitude falls, tight beam wall-kicks, hidden alcoves | Summit Crown Spire + Return Rift |
| 4 | `zerog_arena` | `0.45×` | Open geometric colosseum, rotating energy bars, boost rings | Rotating hazard blades, paired momentum portals (`A↔B`, `C↔D`) | High-chain Shard rings & Tag arena |
| 5 | `lava_reactor` | `1.0×` | Reactor chamber, wall-run gauntlets, moving horizontal slabs | Timed rising magma floor, oscillating crush beams, bounce crusts | Upper Extraction Portal |

---

## 7. Articulated Gorilla Rig, Skins & Cosmetics

### 7.1 Procedural Rig Hierarchy (Godot-Clean Names)

```text
GorillaAvatar_Root
├── Rig_Pelvis (tucked lower body + subtle knee/leg bounce)
├── Rig_Torso (broad sculpted chest, shoulder trapezius, reactor spine core)
├── Rig_Head (sculpted brow ridge, muzzle, jaw, emissive optic eyes)
│   ├── Acc_Visor (none | cyber_slit | hex_shield | rift_cyclops)
│   └── Acc_Headgear (none | obsidian_crown | demon_horns | halo_ring)
├── Rig_Arm_L / Rig_Arm_R (2-bone analytical law-of-cosines IK)
│   ├── UpperArm (deltoid → bicep capsule)
│   ├── Forearm (bulky tapered forearm)
│   └── Hand (oversized knuckles, thumb, emissive wrist energy ring)
└── Rig_Trails (pooled ribbon/point trail emitters per wrist)
```

### 7.2 Skin Registry (`SKINS_DB`)

| Skin ID | Name | Primary Hex | Secondary / Accent Hex | Roughness / Metalness | Special Material Behavior |
| --- | --- | --- | --- | --- | --- |
| `obsidian_prime` | Obsidian Prime | `#181c22` | `#00f59b` | `0.78 / 0.18` | Matte volcanic armor + emerald optics |
| `crimson_apex` | Crimson Apex | `#1a1216` | `#ff2244` | `0.55 / 0.35` | Carbon sheen + neon red power veins |
| `volt_runner` | Volt Runner | `#1f2630` | `#00f59b` | `0.42 / 0.48` | Sleek slate + energized wrist rings |
| `magma_fracture` | Magma Fracture | `#221814` | `#ff6a00` | `0.85 / 0.12` | Cracked basalt + pulsing orange emissive seams |
| `holo_phantom` | Holo Phantom | `#0d2024` | `#00f59b` | `0.15 / 0.10` | Custom GLSL Fresnel + wireframe ghost pass |

---

## 8. External Asset Loader (`AssetManager`) & Audio/Haptics

### 8.1 `AssetManager` Configuration Contract

All external assets live inside one declarative map (`EXTERNAL_ASSETS_CONFIG`). When URLs are `null` or fail to fetch (`404`/offline), the engine seamlessly substitutes procedural PBR canvas textures, procedural geometries, or Web Audio synthesis—zero crashes, zero broken materials.

- **Meshes (`.glb`/`.gltf`):** `gorillaAvatar`, `lobbyHub`, `worldObsidianCore`, `worldAbyssalPits`, `worldCyberJungle`, `worldZeroGArena`, `worldLavaReactor`, `shardPickup`, `portalFrame`.
- **PBR Texture Sets:** `obsidian`, `riftIce`, `magmaCrust`, `energyPad` (`albedo`, `normal`, `roughness`, `emissive`).
- **Audio Clips (`.mp3`/`.wav`):** `slapRock`, `slapIce`, `slapMagma`, `energyPad`, `digCrack`, `digBreak`, `portalWarp`, `shardChime`, `buttonClick`, `tagAlert`.

### 8.2 Web Audio Synthesis Fallbacks

- **Rock Slap:** Filtered pink/white noise burst (`bandpass 260 Hz`, `Q = 1.4`) + sub-body sine drop (`145 → 52 Hz`, `65 ms`).
- **Ice Slime Slap:** High-resonant chime sweep (`580 → 920 Hz`) + silky filtered noise.
- **Magma Bounce:** Deep bass thud (`110 → 35 Hz`) + crackle noise hiss.
- **Energy Pad Launch:** Dual detuned sawtooth arpeggio sweep (`260 → 1040 Hz`, `220 ms`).
- **Dig Crack / Shatter:** Layered metallic/stone transients pitched inversely with remaining HP stage.
- **Portal Warp:** FM-modulated bandpass swoosh + harmonic fifth bell (`330 Hz + 495 Hz`).
- **Speed Whoosh:** Continuous low-gain wind noise oscillator whose filter cutoff and volume scale dynamically with `|vRig| > 8 m/s`.

### 8.3 WebXR Haptics Table

| Event | Intensity | Duration | Pattern |
| --- | --- | --- | --- |
| Surface Slap | `clamp(impact/9, 0.14, 0.85)` | `35 ms` | Single crisp tap |
| Magma Bounce | `0.88` | `95 ms` | Heavy heat kick |
| Energy Pad | `1.00` | `120 ms` | Strong launch impulse |
| Excavate Crack | `0.55` | `45 ms` | Sharp chip |
| Excavate Shatter | `0.95` | `115 ms` | Double punch (`115 ms`) |
| Portal Transit | `0.82` | `90 ms` | Both controllers simultaneous |
| 3D Slap-Button | `0.45` | `28 ms` | Crisp tactile click |

---

## 9. GLB Export Pipeline (Godot 4 OpenXR Ready)

Three dedicated export actions powered by Three.js `GLTFExporter` (`binary: true`):
1. **`amilla_world_*.glb`** — Active world geometry, colliders, portals, shard markers, excavation nodes.
2. **`amilla_lobby_obsidian_core.glb`** — Obsidian Core Sanctuary, practice pit, climbing pillars, mirror wall frame, slap-button pedestals.
3. **`amilla_gorilla_avatar.glb`** — Complete articulated Gorilla Avatar rig with active `SKINS_DB` colors/textures and equipped accessories.

### Material Normalization Guard
Standard GLTF 2.0 does not serialize custom `THREE.ShaderMaterial` programs. Prior to calling `exporter.parse(...)`, the export helper clones the subtree and converts every `ShaderMaterial` (portal vortices, holo phantom skin, mirror glass) into a Godot-safe `THREE.MeshStandardMaterial` preserving dominant tint, emissive color, opacity, and metalness/roughness, while leaving the live runtime scene untouched.

### Godot Naming Convention
- `StaticCol_*` → Auto-generate static trimesh/box collision in Godot (`-col` suffix hint documented in export guide).
- `Portal_*` → Convert to `Area3D` triggers using node transform and custom `userData.targetPortalId`.
- `Excavate_*` → Convert to destructible `StaticBody3D` scripts with `maxHp` metadata.
- `Shard_*` → Collectible `Area3D` pickups.
- `Rig_*` → Hierarchical bone/pivot transforms matching humanoid/gorilla arm IK chains.

---

## 10. Quest 3S Performance Budget

| Metric | Budget Target (Quest 3S @ 90 Hz) | Implementation Strategy |
| --- | --- | --- |
| **Draw Calls** | `< 85` per eye | `InstancedMesh` for debris pool, decorative pillars, trim lights, shards |
| **Triangles** | `< 140k` visible | Clean faceted/chamfered monoliths + low-poly capsules for Gorilla IK |
| **Device Pixel Ratio** | `LOW: 1.0`, `MED: 1.25`, `HIGH: 1.5` | Clamped via `Math.min(window.devicePixelRatio, preset.maxDPR)` |
| **Lighting** | `1` directional + `1` hemisphere + emissive materials | Zero expensive real-time shadow maps on `LOW`/`MED`; optional soft shadows on `HIGH` desktop |
| **GC Allocations** | `0` objects/frame in physics & IK loops | Pre-allocated module-level `Vector3`, `Quaternion`, `Matrix4`, `Box3` scratch pools |
| **Particles** | `240` pooled instances | Single `InstancedMesh` updated via reusable matrix/color writes |
| **Mirror Rendering** | `0` extra render passes | Live Z-mirrored Gorilla Avatar duplicate behind tinted glass plane |
