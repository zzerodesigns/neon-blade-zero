# neon blade: development log & playtest notes

> **Note to AI Agents:** Read this file to understand current bugs, planned features, and user observations. Do not modify the architecture based on this file alone; use it as a task list and context guide.

## 🐛 active bugs
*   **Ramp Snapping (Under-mesh Glitch):** Sliding on long OBB ramps sometimes incorrectly resolves collision downward, trapping the player underneath.
*   **TP Ceiling/Floor Snap:** Teleporting under the map snaps the player to outer edges instead of correctly treating the underside of the floor as a valid ceiling.
*   **AI Aiming Logic:** Neural Override occasionally aims gadgets or teleports into the sky or walls when no valid floor is found in the immediate radius.
*   **Phantom Slashing:** AI sometimes performs attack inputs when the target is technically out of range or behind thin cover, leading to "slashing at nothing."
*   **Survival Instincts:** AI doesn't prioritize `ESCAPE` state aggressively enough when health is low, often getting caught in a `COMBAT` loop until death.
*   **Floating Teleport Marker:** Still persists on certain OBB rotated objects.

## 📝 playtest observations & implementation notes
*   **Twin Citadels Map Implementation:** Structured and placed all 107 arena blocks into a symmetrical dual-citadel arena featuring elevated fortress courtyards (Y=22), towering high bastions (Y=48), central chasm tactical cover, a suspended Great Sky Bridge (Y=36-40), and stepped perimeter parkour routes along the east and west boundaries. Full collision detection, portal, jump pad, and AI bot spawning support active.
*   **EchoBot Context Redirection & Parity:** The virtual scoping context manager is highly effective, allowing EchoBots to seamlessly execute player-level logic like wall-sprinting, counter-blinks, 3D Impulse launches, revive shields, and Golden Blessing charges under the exact same ruleset as the player.
*   **Autoplay AI Navigation Maturity:** Frontier scouting, loop-anchor breaking, natural turn smoothing, and the unified 3D Impulse solver eliminated robotic twitchiness and wall-whip camera snapping while turning Autoplay into an assertive aerial/wall-sprint combatant.
*   **Rigid-Body Ragdoll Weight:** The transition to full 8-vertex rigid-body ragdoll simulations on death gives combat outcomes a substantial mechanical weight. Lock-on tumbling cameras and low-velocity stillness checks ensure visual fidelity while conserving processing overhead once bodies settle.
*   **Hybrid Shadow, Halftone & Instanced Batching Pipeline:** Combining a texel-snapped follow-cam near cascade (`±48m`, 5×5 Epanechnikov + tangential edge reconstruction), a `2048×2048` static Mid cascade, a `4096×4096` baked static Far cascade, and a `512×512` player-locked micro-shadow pass eliminates camera-pan shimmer and distance popping. Batching static map blocks, theme overlays (borders, edge lines, Light ribbons, Halloween stems/faces), and standard enemy outlines cuts thousands of draw calls on `TITAN`/`TITAN_EX` while vertex-driven attribute varyings preserve exact Dark theme grids and 60m–140m outline LOD fades.
*   **Rigid Slope Resolution, Ceiling OBB & Ramp-Crest Continuity:** Resolving ceiling undersides against a posture-synchronized tilted `playerOBB` (`testColliderVsPlayerOBB`) and projecting grounded ceiling contacts onto the supporting ground/slope tangent plane preserves smooth overhang seam gliding without corner-wedge tunneling. Removing `cornerMargin` sinking and multi-pass `isSlopeWedge` switching in favor of v49.7.6's single-pass rigid solid OBB resolution eliminates 0.30m binary vertical snaps at 3-way wall-ramp, corner-ramp, and perimeter-wall intersections, while subtracting `boxCornerLift` in `playerVisualMesh` keeps the third-person cube flush on slopes. Exact flat-cap axial overlap in `testOBBVsCylinder`, AABB filtering on `kinematics`, and flattening-aware `isLaunchingOffSurface`/`isConvexCrestLaunch` checks keep MACHINA spawns, ramp-crest launches, and slope U-turns stable.
*   **Tactile Physics Integration:** The shift to continuous collision detection (CCD) naturally fixed high-speed geometry clipping and created a strong "battering ram" feel. Combined with rigid-body ragdoll tumbling, the simulation possesses significantly more physical weight.
*   **Zero-Allocation & Startup Smoothness:** Global scratchpads combined with upfront GPU shader/VAO pre-compilation and pool warm-up keep combat hitches near zero on first ability use.

## 🎯 current priorities
*   [ ] **Address Ramp Snapping & Teleport Logic:** Fix the Under-mesh logic trapping players in OBB ramps, and refine teleport raycasting to handle floor undersides as ceilings.
*   [ ] **AI Survival & Tactical Retreat:** Refine the `ESCAPE` intention to be more dominant at low health and improve the AI's ability to use cover or rapid teleportation to disengage.
*   [ ] **Gadget Saturation:** Increase the frequency and variety of gadget usage in the `GADGET` state, especially for area denial (Frag/Void).
*   [ ] **Wall Traversal Polish:** Implement dedicated "Wall Slide" and "Wall Run" logic for the AI to chain vertical movements more fluidly.
*   [ ] **Intention Refinement:** Further tune the intention scoring weights to prevent "indecisive" state switching during rapid combat transitions.

## 💡 future ideas & roadmap
### Combat & Weaponry
*   **Explosion Enhancements:** Expand explosion visual variety and color palettes, potentially linking them to combo milestones.
*   **Secondary Combo System:** Introduce a distinct combo tracking system specifically for grenade usage.

### AI & Enemy Behavior
*   **Dynamic AI Profiles:** Implement scalable intelligence and aggression matrices for varied bot behaviors.
*   **Advanced Combat Tactics:** Develop dedicated AI modules for flanking, retreating, and complex attack patterns.
*   **Passive "Inspect" State:** Introduce a non-hostile observation state for cautious or curious bots.

### Visuals & Interface
*   **Floating Damage Numbers:** Implement an optional MMO-style damage counter overlay above enemy HP bars.
*   ~~**Procedural Texturing:** Develop a system to generate consistent, math-based textures without external image assets.~~ (Completed in v48.8.7)
*   **Math-Driven 3D Pipeline:** Investigate rendering pipelines for importing simple 3D geometry as pure mathematical functions.
*   **Combat Typography & FX:** Redesign the strike font and slash particle graphics for greater impact.

### Environment & Level Design
*   **Verticality & Traversal:** Design vertical-focused maps featuring jump pads and ascending platforms.
*   **Environmental Hazards ("Void Bubbles"):** Place static, rhythmically pulsating damage zones that invert local colors.
*   **Dynamic Architecture:** Introduce moving and transforming platforms utilizing procedural generation patterns.
*   **Advanced Spatial Layouts:** Explore 3D maze generation algorithms beyond standard recursive backtracking.
*   **Inter-Map Connectivity:** Implement portals or gates to seamlessly transition between different environments.

### Gameplay Loop & Progression
*   **Dynamic Theme Progression:** Automatically cycle map themes upon reaching significant combo milestones.
*   **Unlockable Environments:** Gate specific themes behind gameplay achievements to create a sense of progression.
*   **Contextual Onboarding:** Integrate a lightweight, trigger-based tutorial script using the existing message popup system.
*   **Hidden "God Mode":** Create secret unlock conditions for a sandbox mode, featuring both peaceful and chaotic variants.
*   **Respawn Mechanics:** Implement fluid player death animations and instant in-place respawning when extra lives are available.
*   **Expanded Modes:** Develop a dedicated training arena and an intuitive quest/objective system.
*   **NPC Interactions:** Introduce non-hostile geometric entities to deliver lore, quests, and tutorials.
*   **Temporal Mechanics:** Prototype game-state and player-position rewind abilities.

### Audio Engineering
*   **Synthesized Melodies:** Integrate procedural Web Audio API melodies as easter eggs or ambient tracks.

## ✅ recently completed concepts
- [x] **Physics Contact Regression Fixes (v49.7.7a):** Fixed MACHINA cylinder-cap spawn-under-floor bugs (`capOverlap` + intact `_anaVec1`/`_anaVec2` basis transforms + kinematic AABB pre-filtering), prevented `Y-AXIS COLLISION` and `STEEP-SLOPE ADHERENCE` from snapping upward ramp-crest launches downward, scoped `isLaunchingOffSurface` to flattening transitions so slope U-turns stay grounded, and restored single-pass rigid solid OBB slope resolution (removing `cornerMargin` and `isSlopeWedge` switching) with `boxCornerLift` visual pivot compensation to eliminate 3-way ramp/wall intersection jitter and snapping.
- [x] **Shadow Precision, Instancing & Surface Contact (v49.7.7):** Added light-space texel snapping across a tightened `±48m` Near cascade, a `2048×2048` Mid static cascade, and a dedicated `512×512` player-locked micro-shadow pass; expanded `+ LIGHTING/SHADOW` with 4 selectable halftone patterns (`DOT GRID`, `HEX DOT GRID`, `DIAGONAL HATCH`, `CROSSHATCH`), solid backing toggle, and opacity/size sliders; batched static world blocks, theme overlays, and standard enemy outlines into instanced GPU draw calls; replaced heavy static `MeshPhysicalMaterial` instances with `MeshStandardMaterial`; eliminated weather loop allocations and duplicate leaf fetches; and added posture-synced `playerOBB` ceiling sliding/adherence and normal-aligned third-person visual pivot tracking.
- [x] **Surface Polish, Material Variation & Shadow Continuity (v49.7.6):** Upgraded far static shadows to `4096×4096` continuous 4×4 box PCF, eliminated near-cascade distant-shadow fadeout and corner-ramp grazing acne while restoring flush floor-contact bias, restored `v46.0` floor reflectiveness and finer grids, added 50/50 Dark/Halloween block finish variation, integrated the `+ LIGHTING/SHADOW` settings toggle beside Brightness, and reordered theme cycling to Light → Halloween → Dark → Neon.
- [x] **Hybrid 2-Cascade Shadow Pipeline & PMREM Sky IBL (v49.7.5):** Added a 2-cascade shadow pipeline pairing a follow-cam real-time near frustum with a baked static arena shadow target, cached PMREM sky IBL radiance on theme switches, and stylized Bayer halftone shadow edge dithering.
- [x] **Autoplay AI Overhaul I–III & EchoBot Parity (v49.7.0 - v49.7.2):** Rebuilt AI traversal and combat with natural smoothed turns, wall-slide/wall-jump pathing, open-space frontier scouting, loop-anchor breaking, high-vantage exploration, unified 3D Impulse trajectory windup planning, upfront GPU shader/VAO pre-compilation, and shared Player/EchoBot combat parity (Golden Blessing, up to 3 extra lives, 3.0s revive shields, Winner Takes All, and predicted gadget throws).
- [x] **True Universal Sliding & Traversal Stabilization (v49.5.1 - v49.6.0):** Resolved steep slope/seam jitter, wedge conflicts, and unintended ceiling slide triggers; unified third-person slide posture and ceiling transition smoothing; added grounded wall-graze protection, single-pass JumpPad triggering, and the live `SPD` HUD readout.
- [x] **Universal Sliding Mechanics & Posture Animation (v49.5.0):** Overhauled sliding physics with universal momentum conservation across floors, slopes, walls, ceilings, and aerial glides. Developed procedural character posture smoothing, tactical sprint diving, strafe banking, jump-crouch anticipation, aerial slide buffering, and decoupled physical matter ballistics.
- [x] **Unified Boot Configuration & Settings Persistence (v49.4.8 - v49.4.9):** Consolidated engine initialization under `BOOT_SETTINGS` with synchronous DOM hydration, interactive release notice tooltips, `localStorage` persistence (`nb_settings_v1`) for themes, maps, movement modes, and loadouts, alongside rotationally symmetric portals and jump pads.
- [x] **Leaf Aerodynamics Continuum Engine (v49.4.3):** Synthesized calm atmospheric drifting with dynamic glider sweeps into a continuous energy spectrum ($E \in [0, 1]$), governing multi-frequency trigonometric leaf and snow particle flutter.
- [x] **High-Velocity Motion Stabilization & Ragdoll Unification (v49.1.1 - v49.2.0):** Eliminated high-speed camera translation judder via a 4-sample rolling frame-delta buffer (`dtHistory`), stabilized vertical ground-snapping, and standardized 8-vertex player and bot ragdoll tumbling.
- [x] **Continuous Collision Detection & Spatial Diagnostics (v49.0.5 - v49.0.8):** Implemented swept collision verification (CCD) against high-velocity tunneling, real-time 3D coordinate HUD (`#pos-display`), and procedural polyhedral obstacle blocks.
- [x] **Twin Citadels Map, UI Glassmorphism & Start Architecture (v48.9.9 - v49.0.4):** Symmetrical 107-block dual-citadel fortress arena, liquid-glass drop-down map indicator menu (`.map-dropdown`), and slanted/circular start button architecture.
- [x] **Machina Map, Kinematic Platforms & Dash Ability (v48.9.0 - v48.9.4):** Added Dash ability with hold-to-charge impulses, kinematic moving platform engine (`MovingPlatform`) for elevators and rotating hubs, and customizable binary glyph slash overlays.
- [x] **Third-Person Perspective, Crescent Slash Shaders & Traversal Maps (v48.8.8):** Implemented an over-the-shoulder third-person camera with collision-aware raycasting and a theme-adaptive holographic player avatar. Replaced 2D slashes with procedurally generated 3D crescent ribbon geometries with arc-fading GLSL shaders and 7 randomized attack slant angles. Introduced high-speed traversal maps (`ARENA_EX`, `TITAN_EX`) with banked vaulting rings and spiral wall-runs. Unified player death and ragdoll physics with complete input suppression until respawn breakout, fixed Golden Buff explosion instant-kills, enabled grenade vulnerability under passive Blaze, and added synchronized 5s corpse/burn fading.
- [x] **Themes & Visual Polish (v48.8.7):** Overhauled the rendering pipeline with custom procedural shaders for the floor, walls, and skybox. Introduced distinct atmospheric environments with celestial bodies and real-time cosmic gradients for all four themes. Migrated obstacle materials to a localized dimension shader to render sharp, constant-width edge glows, and upgraded snow particles to screen-facing billboarded sprites with natural swaying physics.
- [x] **Ceiling Dynamics & Traversal Polish (v48.8.6):** Unified ceiling sliding and gluing to work seamlessly on AABB, OBB, and sloped/ramp ceilings. Improved the velocity vectors so sliding down under ramps is smooth and preserves momentum. Corrected teleportation raycast/marker interaction issues so resolving against any rotated box/ramp bottom surfaces works correctly.
- [x] **Scoped EchoBots & Tech-Glass Shaders (v48.8.5-WIP1):** Upgraded Three.js to `r136`, implemented zero-allocation particle, trail, and weather pooling systems, built the scoped `EchoBot` AI with score siphoning, procedural 3D Maze level, custom GLSL tech-glass shaders, predictive Autoplay navigation, wall-sprinting, physical ragdoll death states, and SVG blur HUD filters.
- [x] **Smooth Sliding & Physics Optimization (v48.7.2):** Consolidated OBB physics via Unified Horizontal Resolution, implemented ground-snapping for slope stability, and added universal dynamic camera tilt alongside critical UI and projectile fixes.
- [x] **Tactile Physics & Stasis Integration:** finalized the v48.7.0 baseline including ragdoll tumbling and temporal dilation.

## 🗄️ shelved / experimental bench
- [ ] **Decoupled IPC Engine (Neural Shadow Core):** Attempted to split the 3D engine and physics into a Dedicated Web Worker with `SharedArrayBuffer` synchronization. Successfully implemented the logic but encountered insurmountable "silent crashes" in hosted environments lack cross-origin isolation headers. Shelved in v48.7.0 (Restored).

## 📖 version history / patch notes

### v49.7.7a - Physics Contact Regression Fixes
*   **MACHINA Cylinder & Kinematic Spawn Fix:** Added exact flat-cap axial overlap rejection (`capOverlap`) in `testOBBVsCylinder` and reused `_anaVec3`/`_anaVec5` for `locStart`/`locEnd` so `_anaVec1` and `_anaVec2` remain intact when transforming contact normals back to world space. Filtered `MapManager.current.kinematics` by AABB intersection (`_playerQueryBox` / `this.playerBox`) before pushing platforms into collision and ground-snapping checks so distant moving geometry cannot pull the player under the floor.
*   **Ramp-Crest Launch Stability & Slope U-Turns:** Added `isLaunchingOffSurface` and updated `isConvexCrestLaunch` thresholds (`this.groundNormal.y < 0.95`) in `Y-AXIS COLLISION` plus a `this.velocity.y <= 0.5` guard in `STEEP-SLOPE ADHERENCE` so upward launches off ramp crests clear lips cleanly without downward snapping. Scoped `isLaunchingOffSurface` to flattening surface transitions (`_groundNormal.y >= 0.99 || _groundNormal.y > this.groundNormal.y + 0.02`) so downward slope U-turns retain smooth floor adherence.
*   **Rigid OBB Slope Resolution & Visual Alignment:** Removed `cornerMargin` slope sinking and multi-pass `isSlopeWedge` switching across `GROUND SNAPPING`, `UNIFIED COLLISION RESOLUTION`, and `STEEP-SLOPE ADHERENCE`, restoring v49.7.6's single-pass rigid solid OBB collision to eliminate 3-way wall-ramp, corner-ramp, and perimeter-wall snapping while keeping ceiling OBB sliding intact. Updated `playerVisualMesh` slope grounding to subtract `boxCornerLift` (`halfW * |nx| + halfD * |nz|`) before dividing by `norm.y`, keeping the third-person cube flush on slopes while preserving lean pitch/roll compensation.

### v49.7.7 - Shadow Precision, Instancing & Surface Contact
*   **Texel-Snapped 3-Cascade Shadows & Player Micro-Shadow Pass:** Tightened the real-time Near cascade (`dirLight`) from `±64m` to `±48m`, introduced an intermediate `2048×2048` static Mid cascade (`midShadowTarget`) for medium-range sharpness on giant maps, added light-space orthonormal texel snapping (`animate()` and `bakeMidShadowMap()`) to stop shadow shimmer during slow camera pans, and added a dedicated `512×512` player-locked micro-shadow pass (`playerShadowTarget`) while removing `playerVisualMesh` from coarse `dirLight` shadows. Upgraded Near filtering to `sampleCascadeEpan5` with tangential edge reconstruction and streamlined Mid/Far sampling (`sampleMidFarCascade`) with a 5-tap early exit.
*   **Custom Halftone Dither Controls & Ground Z-Fight Guard:** Expanded `+ LIGHTING / SHADOW` with 4 selectable screen-space patterns (`DOT GRID`, `HEX DOT GRID`, `DIAGONAL HATCH`, `CROSSHATCH`), a **Solid Shadow Backing** toggle (`solidBase`), a **Dither Opacity** slider, and a **Dither Size** slider calibrated to a clean 75% maximum dot/line footprint (`v5` persisted settings). Added `GROUND_Z_FIGHT_OFFSET` (`0.005`) for floor-resting static blocks, walls, and cylinders, plus on-demand Neon PMREM sky caching (`ensureNeonEnvMap()`).
*   **Instanced Outlines, Static World Batching & Weather Optimization:** Batched standard enemy outlines inside `BotInstancedRenderer` via `InstancedBufferGeometry` (`THREE.LineSegments`), preserving `60m–140m` LOD fades, Neon/default outline colors, special bots (`GOLDEN`/`ECHO`), and `die()` corpse handoffs. Added `buildStaticBatches(ms)` to instance static blocks and theme overlays (borders, `boxEdgeLines`, Light ribbons/bows, Halloween stems and 4 face variants) while keeping invisible raycast/physics colliders intact and passing Dark block attributes through vertex varyings for Three.js r136 compatibility. Migrated static PBR materials from `MeshPhysicalMaterial` to `MeshStandardMaterial`, hoisted `updateWeather()` scratchpads/lookups, eliminated duplicate `u_leafTex` texture fetches, and added exact cell/radius early-outs in `leafPattern`.
*   **Flush Slope Grounding, Tilted Ceiling OBB & Wedge Seam Resolution:** Eliminated ramp hovering gaps across `PlayerController.physicsStep`, ground snapping, and `STEEP-SLOPE ADHERENCE` via `cornerMargin` overhang subtraction while syncing the third-person `playerVisualMesh` posture (`updatePosture()`) and surface-normal pivot offsets (`visualGroundNormal` / `visualCeilNormal`) so corners rest flush on ramps and sloped ceiling undersides. Introduced a posture-rotated `playerOBB` (`testColliderVsPlayerOBB`) plus `CEILING-SLOPE ADHERENCE` (`_ceilSnapOBB`) to sustain smooth ceiling sliding down to floor contact, unified grounded ceiling/slope pinch guards so steep trapezoid faces and 3-way corner wedges deflect cleanly along the tangent seam, and added opposing-slope V-wedge pre-detection (`wasInSlopeWedge`, `0.08m` spatial continuity pad, 3 resolution passes, `cornerMargin = 0`, wall-state suppression, and normalized `_wedgeSumNormal` grounding) to eliminate opposing-face submergence in valleys such as `MEGA_GYM`'s pyramid-trapezoid seam.

### v49.7.6 - Surface Polish & Shadow Continuity Update
*   **Continuous `4096×4096` Hybrid Shadows & Contact Grounding:** Replaced far-shadow filtering with a `4096×4096` continuous 4×4 box PCF, expanded the follow-cam near frustum to `±64m`, and refined near/far cascade blending (`farEdgeTrimmed`) so distant tower shadows stay visible as you approach while near borders stay crisp and straight. Added pre-dither grazing-angle (`N·L`) self-shadow fadeout to eliminate corner-ramp acne stripes and restored `v49.7.5` `dirLight` biases (`bias: -0.00006`, `normalBias: 0.015`, `-150..650`) for flush character floor contact.
*   **Floor Reflectiveness, Emissive Restraint & Per-Block Variation:** Restored `v46.0`-inspired GGX specular and Fresnel floor reflectiveness with finer grid lines across Light, Dark, and Neon floors while toning down Neon and Dark floor emissiveness. Added a 50/50 per-block surface variation so half of Dark blocks gain higher specular sheen (`u_reflBoost`) and half of Halloween blocks use a rougher matte finish (`extraRough`), paired with richer randomized pumpkin tones and deeper Halloween fog.
*   **Lighting/Shadow Controls & Theme Cycle Order:** Added the `+ LIGHTING/SHADOW` hover dropdown directly alongside the shortened Brightness slider (`HALFTONE DITHER` vs. `CRISP SOLID`) and reordered `toggleTheme()` cycling to **Light → Halloween → Dark → Neon**.

### v49.7.5 - Hybrid Shadow & Visual Fidelity Update
*   **2-Cascade Hybrid Shadow Pipeline:** Paired a real-time follow-cam near shadow frustum (`dirLight`, `PCFSoftShadowMap`) with a one-time baked static arena shadow map (`staticShadowTarget`) and zero-allocation shadow camera tracking.
*   **PMREM Sky IBL & Halftone Edge Dithering:** Added procedural skybox PMREM radiance caching on theme changes and Bayer 4×4 halftone shadow dithering.

### v49.7.2 - Autoplay AI Overhaul III & Combat Parity
*   **Unified Full-3D Impulse Solver:** Added per-tick windup angle planning for momentum-aware launches, jukes, reversals, staggered fall-breaking, smooth slope slides, and jitter-free air control.
*   **Shared Player/EchoBot Combat Parity:** Synchronized Golden Blessing charges (6-miss cap), up to 3 extra lives, 3.0s revive invulnerability shields (`resurrectShieldTimer` with helix visuals), Winner Takes All score siphoning, predicted gadget throws, and separate traversal vs. combat Q teleports.

### v49.7.1 - Autoplay AI Overhaul II
*   **Frontier Scouting & Route Intelligence:** Added open-space frontier candidate scouting with shoulder-width corner clearance, loop-anchor breaking, full-duration power sliding, and periodic high-vantage vertical exploration.
*   **Mobility Precision:** Aligned live Q teleport landing previews on elevated platforms, added reactive counter-blink enemy chasing, steered Impulse gap-closing, and enforced LOS checks on JumpPad and Portal routing.

### v49.7.0 - Autoplay AI Overhaul I
*   **Autonomous Traversal & Pacing Rebuild:** Replaced snapped turns with natural camera smoothing; added active wall-slide/wall-jump pathing, stamina-aware sprinting and crouching, deliberate multi-jumps, wall-contact camera-whip fixes, and sprint/animation stabilization.
*   **Upfront GPU Pre-Compilation:** Added initial shader/VAO pre-compilation and object pool warm-up to eliminate first-use action stutters.

### v49.6.0 - True Universal Sliding (`v49.5.1` – `v49.6.0`)
*   **Edge-Case Hardening (`v49.5.1` – `v49.5.2b`):** Eliminated steep-slope adherence jitter, floor/ramp seam micro-bounces, wedge geometry conflicts, and unintended ceiling slide locks.
*   **Posture, Trails & Speedometer HUD (`v49.6.0`):** Unified third-person character lean across all surfaces, smoothed ceiling transition snaps, anchored airborne trails cleanly, feathered slide/audio fadeouts, protected grounded wall-grazes, enforced single-pass JumpPad triggers, and added the live `SPD` HUD readout under Developer Options.

### v49.5.0 - Universal Sliding Mechanics
*   **Universal Momentum Conservation:** Re-engineered traversal physics to eliminate artificial velocity damping when transitioning between surfaces. Sliding preserves tangent velocity and kinetic energy seamlessly across floors, angled slopes, vertical walls, inverted ceilings, and aerial glides.
*   **Dynamic Slope Traversal (Downhill & Uphill):** Downhill descents apply tangential gravitational acceleration allowing exponential speed building. Uphill slides convert forward kinetic energy into climbing momentum with proportional friction decay rather than abrupt stops. Enhanced sub-step ground-snapping prevents micro-bouncing on steep declines.
*   **Lateral Wall & Ceiling Dynamics:** Sliding into vertical surfaces engages dynamic wall contact with a 30% gravity reduction for horizontal wall-runs and climbs. Inverted surface normals redirect momentum along ceilings and angled overhangs with corresponding character lean.
*   **Procedural Character Kinematics & Posture:** Added adaptive avatar posture smoothing (`animLerpRate`), sprint diving, strafe banking, jump-crouch anticipation, and mid-air slide buffering for natural parabolic flight arcs.
*   **Matter Ballistics Integration:** Developed physical projectile trajectories independent of camera raycasts, maintaining true ballistic origins during rapid traversal.

### v49.4.8 - Settings Persistence & Boot Configuration
*   **Unified Boot Configuration (`BOOT_SETTINGS`):** Centralized engine initialization parameters, default loadouts, map presets, and UI notices into a single immutable configuration block with synchronous DOM hydration.
*   **Persistent Preferences:** Integrated browser `localStorage` storage (`nb_settings_v1`) to automatically save and restore visual themes, active arena, movement mode, and gadget keybindings across sessions.
*   **Traveral Symmetry Polish (v49.4.9):** Placed precision-calibrated jump pads and directional portal pairs across maps with 180-degree rotational coordinate symmetry and seamless velocity preservation.

### v49.4.3 - Aerodynamic Continuum Engine
*   **Dynamic Particle Continuum:** Unified tranquil atmospheric drifting and high-energy glider swoops for snow and zen courtyard leaves into a continuous mathematical energy spectrum ($E \in [0.0, 1.0]$).
*   **Aerodynamic Math:** Governs multi-frequency trigonometric swaying, spatial 3D wind sampling ($x, y, z$ phase offsets), and aerodynamic lift cushioning ($10\text{--}20\%$ descent deceleration during lateral glides).

### v49.2.0 - Ragdoll Physics Unification
*   **Standardized Ragdoll Tumbling:** Fully aligned player and enemy bot ragdoll physics with 8-vertex impulse transfer, true 3D angular torque, ground friction, and an `isNaturallyStill` kinetic dampening gate to ensure clean, jitter-free resting on terrain.

### v49.1.1 - High-Velocity Smoothness & Motion Stabilization
*   **Frame-Delta Stabilization:** Eliminated high-speed camera translation judder using a 4-sample rolling frame-delta buffer (`dtHistory`).
*   **Sub-Step Wall Smoothing:** Removed micro-stutter vibrations during high-velocity wall-pulls and standardized vertical ground-snapping on steep descents.
*   **Dynamic FOV Warping:** Introduced speed-adaptive field of view dilation (80° to 95°) during high-momentum slides and dashes.

### v49.0.8 - Continuous Collision Detection (CCD)
*   **Swept-Sphere Verification:** Implemented continuous collision sweeps along velocity vectors, eliminating tunneling and geometry clipping through thin walls, ramps, and obstacle boxes at extreme traversal speeds.

### v49.0.5 - Real-Time POS Dev Tool & Polyhedral Blocks
*   **Position Readout HUD:** Added live 3D player coordinate display (`#pos-display` / `"Show POS"` toggle) in the top-right header for real-time spatial diagnostics during level design.
*   **Procedural Polyhedral Geometry:** Added Rhombic Dodecahedra, Octahedra, and Tetrahedra building blocks to procedural map generation.

### v49.0.0 - Twin Citadels Arena & Map Dropdown
*   **Twin Citadels Map:** Constructed a symmetrical 107-block fortress arena featuring dual elevated courtyards (Y=22), towering high bastions (Y=48), central chasm cover, and the suspended Great Sky Bridge (Y=40).
*   **Glassmorphic Map Dropdown:** Introduced the liquid-glass drop-down map indicator menu (`.map-dropdown`) with backdrop blur and hover flyouts, developed through the `v48.9.9 WIP` series.
*   **Start Screen Overhaul (v49.0.4):** Redesigned the main menu layout with futuristic slanted selectors (`.btn-start-skewed`) and circular action buttons.

### v48.9.4 - Machina Map & Kinematic Platform Physics
*   **Kinematic Platform Engine (`MovingPlatform`):** Built real-time moving, sweeping, and rotating platforms with synchronized SAT collision resolution and dynamic matrix/OBB updates.
*   **Machina Arena:** Industrial testing layout featuring oscillating linear elevators, central rotating hubs, and pendulum sweeps.

### v48.9.0 - Dash Mobility Ability
*   **Dash Integration:** Added Dash as an alternate primary mobility ability in the Q slot with instant kinetic blasts, hold-to-charge impulses, and in-game quick-swapping (`Tab + Q`).

### v48.8.8 - Third-Person Perspective, Crescent Slash Shaders & Traversal Maps
*   **Third-Person Action Camera:** Added an over-the-shoulder third-person camera mode with collision-aware raycasting from player center of mass to prevent geometry clipping, fully togglable via system settings.
*   **Holographic Player Avatar & Theme Shaders:** Built a custom player mannequin mesh with a GLSL shader (`playerGlowMat`) that dynamically renders outer body edge outlines, scanlines, and Fresnel rim lighting tailored to match each theme (frosted ice in Light, stealth outlines in Dark, digital scanlines in Neon, flickering pumpkin embers in Halloween).
*   **Procedural 3D Crescent Moon Slashes:** Upgraded slashes to procedural 3D crescent ribbon geometries with sinusoidal width tapering, arc-fading GLSL shaders, radial edge glow, and a diverse slash angle setting picking from 7 distinct attack slant angles.
*   **Experimental Traversal Maps (`ARENA_EX` & `TITAN_EX`):** Engineered new architectural levels with sloped centrifugal vaulting rings, ascending spiral parkour staircases, and dual-track parallel spiral wall-runs using oriented bounding boxes.
*   **Unified Player Death & Ragdoll Physics:** Standardized player death physics with enemy bot ragdolls using a 1.8m collision bounds box (0.9m center offset). Integrated 3D angular tumbling, floor contact impulses, ground drag, and `isNaturallyStill` kinetic dampening.
*   **Complete Death Input Suppression & Interactive Breakout:** Added strict `isDead` state guards to suppress all slashes, jumps, teleports, gadget aiming, and movement until a 10s death timer elapses, displaying a "PRESS ANY KEY TO CONTINUE" prompt after 5s for manual respawn.
*   **Combat Logic & UI Stability Fixes:** Restricted Golden Buff instant kills strictly to blade slashes (`isSlash = true`), updated grenade impact blasts to deal non-fire damage (`isFire = false`) so explosions kill players under passive Blaze, synchronized dead bot burn timers with 5s corpse fading, and stabilized Echo Bot score UI backdrop blur rendering.

### v48.8.7 - Themes & Visual Polish
*   **Procedural Theme-Specific Skyboxes:** Integrated a dynamic, camera-tracking skybox sphere utilizing custom GLSL shaders to render real-time atmospheric gradients and celestial structures tailored to each theme (cosmic nebulas, synthwave wireframes, dawn cloud layers, and silhouette backdrops).
*   **Coordinate-Mapped Triplanar Shaders:** Replaced standard textures with a unified coordinate-driven shader that maps floor and wall geometry in world-space coordinates, eliminating visual stretching, mirroring, and seams across non-standard structures.
*   **Local-Dimension Obstacle Shaders:** Implemented a specialized decorator shader for dark-themed obstacles that calculates physical mesh dimensions dynamically to enforce uniform, scale-invariant edge glows and pulsing circuit paths regardless of object scale or rotation.
*   **Billboarded Particle Refactoring:** Upgraded weather snow particles from 3D plane meshes to camera-facing billboarded sprites. Integrated trigonometric wave offsets to simulate realistic atmospheric flutter and drift, resolving clipping artifacts against flat geometry.

### v48.8.6 - Ceiling Dynamics & Traversal Polish
*   **Unified Ceiling Physics & Gluing:** Standardized ceiling gluing and slide behaviors across all geometry types. Resolving collisions against flat ceilings, ramps, AABB bounds, and rotated OBB bottom surfaces now uses unified normal-based velocity redirects.
*   **Smooth Ramp Sliding:** Adjusted the velocity resolution vectors when sliding along or under sloped/angled ceiling structures, preventing vertical snags and maintaining a continuous, fluid slide flow that matches normal wall traversal.
*   **Interactive Teleport Target Alignment:** Corrected teleportation raycast/marker interaction issues when pointing at rotated OBB bottom surfaces or ramps, ensuring they are correctly treated as ceiling boundaries with consistent visual marker feedback.

### v48.8.5 - Architecture & Rival AI
*   **Three.js Renderer Upgrade (r136):** Upgraded the foundational rendering pipeline from `r128` to `r136`, establishing a stable rendering environment for uniform bindings and dynamic GLSL shader clocks.
*   **Zero-Allocation Engine Paths:** Refactored the engine tick, particle, trail, and weather pooling systems using a zero-allocation mathematical model. Implemented active particle tracking indices and pre-warmed, cached snow/leaf geometries to eliminate dynamic heap allocations during gameplay.
*   **The Scoped EchoBot AI:** Introduced the `EchoBot` class extending `Enemy`, which executes a virtual instance of the `PlayerController` and `AutoplaySystem` via a context-scoping manager that redirects camera, player, input, and target matrices.
*   **Score Siphoning Mechanic:** Integrated high-stakes combat economics where EchoBots steal accumulated scores upon defeating the player, which can be fully reclaimed along with resource refreshes and bonus lives upon defeat.
*   **Multi-Story Traversal & 3D Maze Map:** Created the `3D_MAZE` layout procedurally carved using a 3D recursive backtracker spanning-tree algorithm, integrated with vertical jump pads and horizontal thrust pads.
*   **Cylinder Hub & Precise OBB Solver:** Transformed the Gym level's center hub into a hollow cylinder, supported by an updated OBB-to-cylinder intersection solver.
*   **Procedural Tech-Glass Shaders:** Developed four custom GLSL shaders (`glassBorderMat` for edge glows, `glassFresnelMat` for glancing reflections, `glassEnergyMat` for scrolling energy scanlines, and `glassTintedMat` for high-reflection dark surfaces).
*   **Predictive Targeting & Traversal AI:** Refactored autoplay navigation with predictive targeting using relative velocity projections, multi-stage teleport path planning, and an "Interception Swirl" drive-by combat slalom behavior.
*   **Vertical Gameplay (Wall-Sprinting):** Added the `isWallSprinting` state, allowing players to run horizontally or climb upward on steep vertical surfaces with an active 30% gravity reduction.
*   **Rigid-Body Ragdoll Override:** Replaced the default death sequence with physical 8-vertex rigid-body ragdoll simulations. Added a lock-on tumble camera and a low-velocity stillness detector to cleanly halt gravity physics on rest.
*   **HUD Blur Mask & Dual-Axis Reveal UI:** Engineered SVG-based HUD backdrop masks utilizing screen-space clip paths for high-density blurring, paired with a dual-axis hover expansion mode for responsive narrative reveals on shader demonstrators.
*   **Audio Pipeline Optimization:** Implemented pre-allocated white-noise wave buffers to remove sword-swing latency, alongside concurrent spatial sliding tracks for multiple active sliding entities.

### v48.8.0 - Thermal Dynamics & Kinetic Flow
*   **The BLAZE Passive Subsystem:** Implemented BLAZE as a distinct "Passive" skill layer (toggled via Caps Lock) that converts ground sliding into persistent thermal hazard trails, dynamically bound completely within the stamina consumption economy with strict hysteresis thresholds.
*   **Thermal Hierarchy & Protection Matrices:** Built a robust Active vs. Passive fire system preventing infinite combustion loops. Player-generated active sources ignite entities, yielding secondary ambient-damage passive embers. Supported aggressive tactical playstyles by hardcoding a 1HP survival safeguard against self-inflicted thermal death.
*   **Weapon Synergy (Blazing Arsenal):** Modulated the core loadout under the BLAZE state—Sword Slashes spawn tightly packed tracking embers, and projectiles adopt thermal properties. Frag grenades completely detonate into high-density thermal bursts, and Stasis fields invert to an orange hue, scorching trapped entities with local tick-damage.
*   **True Temporal Stasis Effects:** Deepened physics synchronization by tying global particle update queries directly against `localDt` multipliers. Environmental weather, localized sparks, and sliding embers now flawlessly execute slow-motion bullet-time representations directly inside cast Stasis fields.
*   **Particle Buffer Hardening & Priority LOD:** Handled massive simulation influxes safely by splitting high-duration assets into a decoupled `_trailPool` (400 slots). Engineered a rigorous priority-skip indexing system protecting player inputs perfectly against rendering exhaustion, combined with distance-based emission culling on distant AI targets.
*   **Tactical Action Fluidity & UI Integration:** Maximized kinetic combat flow by bridging menu actions strictly into gameplay inputs, allowing full gadget cycling via `[TAB] + [F/R/E]`. Cleaned up the HUD visual geometry tightening cluster padding and dedicatedly mapping BLAZE into a distinct visible slanted bar. Transferred Autoplay runtime trackers internally to UI tooltips.
*   **Arena Dynamics & Physical Polish:** Abstracted typical Jump Pads outward from singular instances into a 5-charge rolling trigger stack. Reverted spatial variables opening up true radial kinetic overlaps effectively launching massive clusters of ordnance and bot assemblies horizontally.

### v48.7.2 - Smooth Sliding & Physics Optimization
*   **Unified Horizontal Resolution:** Refactored oriented bounding box (OBB) physics into a single horizontal pass. This completely eliminated "sandpaper" directional friction on rotated obstacles, allowing smooth multidirectional sliding on all slanted surfaces.
*   **Downward Slope Drift & Snapping:** Removed aggressive downhill vertical velocity zeroing. Implemented a sub-step ground-snapping probe so players securely drift and stick to steep drop-offs at high speeds without bouncy, bouncy gravity stutters.
*   **Universal Dynamic Tilt:** Modernized the camera banking system. Tilt intensity now mathematically scales via a dot product intersection calculating view vectors against surface normals, triggering flawless lean transitions on steep slopes/walls and auto-zeroing safely on flat floors.
*   **Settings UI & Freeze Patches:** Upgraded the system settings modal with matching "RESET DEFAULT" and "CLOSE" buttons. Resolved a critical initialization bug causing hard main-thread lockups when grenades hit static map geometry.

### v48.7.0 (Restored Baseline) - Decoupled Architecture Rollback
*   **Engine Rollback:** Rolled back `index.html` and `architecture.md` to the v48.7.0 baseline. The multi-threaded "Neural Shadow Core" experiment (v48.7.1x) has been shelved due to persistent initialization failures in restricted hosted environments.
*   **IPC Deprecation:** Removed the Service Worker (`sw.js`), SharedArrayBuffer memory mapping, and OffscreenCanvas delegation. All physics, rendering, and logic are once again handled by the main thread to ensure universal compatibility.
*   **Documentation Sync:** Cleaned up versioning strings across the application to reflect the return to the stable v48.7.0 feature set.

### v48.7.1 - v48.7.1f: Experimental Decoupled Engine (Neural Shadow Core) - [SHELVED/FAILED]
*   **The Experiment:** An ambitious architectural attempt to decouple the Three.js renderer and physics engine into a Dedicated Web Worker using `OffscreenCanvas` and `SharedArrayBuffer` (SAB) memory mapping. The goal was to bypass Chromium's main-thread IPC bottlenecks and achieve true multi-threaded performance.
*   **The Failure:** Encountered insurmountable security restrictions in hosted environments. Modern browsers block `SharedArrayBuffer` initialization in iframes (like the AI Studio preview) unless specific Cross-Origin Isolation headers (COOP/COEP) are present.
*   **Iteration Polish (a through f):**
    *   **IPC & Sync:** Implemented atomic memory synchronization and strict I/O fencing (v48.7.1 - v48.7.1b).
    *   **Hosted Hardening:** Added "SAB Ghost" detection, worker panic fallbacks, and automatic main-thread takeover logic to prevent soft-locks in restricted environments (v48.7.1c - v48.7.1f).
    *   **UI Bridging:** Abstracted DOM interactions into a centralized `DOM_UI` proxy to work around worker-thread limitations.
*   **Outcome:** Despite technical successes in local/isolated environments, the complexity and fragility of the fallback systems compromised the project's "Single-File Offline" portability. The experiment was fully shelved in favor of the v48.7.0 monolithic baseline.

### v48.7.0 - Tactile Ragdoll Physics & Stasis Gadget Loadout
*   **Gadget Loadouts:** Expanded the fixed keybind system to support a dynamic UI Loadout system, letting users map F,R,E to any available gadget via the Pause menu, featuring symmetrical geometric neon-blue designs and tactile audio feedback loops.
*   **Stasis Field (Temporal Dilation):** Implemented a new gadget (STASIS) that dynamically manipulates the `timeScale` parameter passed to the entity loop. Entrants (Player, Bot, Projectile) inside its radius operate at 0.1x physics speed globally. Styled visually as an inverted, matte-core void implosion with an outward-shattering expansion.
*   **Combat Weight & Scaling:** Sword damage scales exponentially with player velocity. Added tangible physics nudges on strikes and explosive radial impacts on death. HP bars were refactored to dynamically track the absolute highest geometric vertex of a bot's bounding box.
*   **Universal Kinetic Projectiles:** Projectiles resolve true physical impacts between each other and players/bots. Players can sweep or "kick" bouncing grenades, thrown grenades bounce authentically off of AI bots, and sticky gadgets dynamically track offset vertices on rotating targets to stop "hovering". A sword parry mechanic actively deflects mid-air gadgets and accelerates their timer.
*   **Ragdoll Tumbling Physics:** Refactored the bot fall sequence into a full rigid-body integration. Bots accurately inherit angular torque and horizontal sweep vectors off heavy momentum transfers across an 8-vertex collision check. Micro-bouncing jitter was resolved using an `isNaturallyStill` check that natively halts gravity physics when kinetic energy dissipates, transitioning bots smoothly into the `FALLEN` state.
*   **Swept-Sphere CCD (Tunneling Fix):** Fixed high-velocity slides completely skipping bot hit-boxes. Injected a Continuous Collision Detection pass using relative dot-impact integration—turning sliding player models into impenetrable batting-rams that realistically stall movement. Extended raycast limits prevent juggling despawns.
*   **Meta-State Isolation:** Deflected ordnance and physical strikes on grounded corpses are rigorously filtered from the metrics through an `isScoringHit` gate, preserving precise combo and style matrix calculations.

### v48.6.4 - Geometry, Theming, and Palette Overhaul
*   **Inverted Hull Outlines:** Bypassed WebGL line-width limitations using a performant, texture-based "Inverted Hull" technique to create thick, stylized outlines for all obstacles (AABB and OBB). Resolved aliasing via LinearFilter and 512x512 resolution.
*   **Gym Map Geometry:** Mathematically corrected perimeter ramp geometry to align perfectly flush with walls and corners.
*   **Unified Theming:** Unified OBB and AABB theming architecture so all rotated obstacles correctly inherit dynamic color palettes and seasonal decorations (ribbons, pumpkin faces), while strictly excluding structural ramps from decorations.
*   **Pumpkin Faces & Leaves:** Added 4 distinct pumpkin face variations with physical 3D thickness and randomized falling leaf colors and sizes.
*   **Minimap Projection:** Upgraded the minimap to accurately project and render rotated OBBs using a 2D convex hull algorithm.
*   **Dark Theme Palette:** Refactored Dark theme colors into a 100-color `DARK_PALETTES` array, creating a diverse mix of subdued blues, greys, earthy tones, and greens, while reducing the spawn rate of pinks and teals. Darkened the floor to `0x12151c` and stabilized fog density multipliers.

### v48.6.3 - Golden Bot Integration & Minimap Optimization
*   **Golden Bot:** Added a high-value Golden Bot designed as an advanced practice target. Final tuning: 0.8x scale, 1.5x HP, 5x energy, 2.5x stamina regeneration, and 0.5x damage taken relative to standard bots.
*   **Minimap Overhaul:** Completely rewrote minimap rendering to use an offscreen static canvas, eliminating per-frame spatial queries and achieving a flawless 60FPS.
*   **Narrative Onboarding:** Integrated universal hints for Minimap usage (10s) and Golden Bot tracking (17s) on all non-GYM maps.
*   **Bot Recycling:** Implemented a failsafe system to catch entities falling out of bounds (Y < -50) and safely respawn them within the arena.
*   **Golden Buff System:** Defeating the Golden Bot grants a one-hit-kill buff strictly limited to sword slashes. The buff is revoked after 5 missed swings.
*   **Visual & UI Polish:** Refined the Golden Bot's material to a true metallic gold finish, added a sparkling aura, and implemented a clamped minimap indicator for tracking out-of-range targets.

### v48.6.2 - Autonomous Tactical Refinement
*   **Zero-Allocation Architecture:** Migrated all spatial and mathematical calculations to global scratchpads (`_aiDir`, `_aiTemp`, etc.) to eliminate garbage collection stutters.
*   **Intention Scoring Framework:** Replaced the basic state machine with a nuanced goal evaluator (`ESCAPE`, `ENGAGE`, `HUNT`, `EXPLORE`) that weights priorities based on health, energy, and momentum.
*   **Neural Momentum:** Introduced a momentum tracking system that rewards successful combat actions with increased aggression and tracking precision.
*   **Survival Override:** Implemented an absolute escape override at critical health thresholds (<= 40%) to prioritize survivability.
*   **Fluid Traversal:** Refined continuous sliding patterns and height-aware jumping logic for better navigation of complex vertical geometry.
*   **Camera Stability:** Optimized camera interpolation and removed jitter from aiming logic during gadget execution.
*   **Gadget Optimization:** Implemented centroid-based cluster aiming for more effective gadget deployment.

### v48.6.1 - Neural Override 1.1 (Spatial Awareness)
*   **Spatial Intelligence:** Integrated `checkGapForward` and `checkWallForward` raycasting. The AI now jumps over pits and anticipates walls.
*   **Wall Interaction:** AI now actively seeks walls to trigger sliding and performs wall-bounces when airborne.
*   **Stuck Recovery:** Added a `stuckTimer` that triggers a jump if the AI's position remains static for too long.
*   **Gadget Refinement:** Impulse gadget now uses `pitchOverride` to look down for self-launching. Reduced aiming delays for all abilities (0.3s - 1.5s).
*   **Visual FX:** Added "Neural Override" status text with CSS wipe animations and color-coded states (Cyan for enabled, Red for disabled).
*   **Settings:** Expanded the settings modal with Brightness, Volume, FPS display, and Wall Tilt controls.

### v48.6.0 - Neural Override - Autoplay System
*   **Autoplay Core:** Introduced the `AutoplaySystem` (activated via "AUTO" cheat).
*   **Intention System:** Implemented a high-level goal evaluator (`ESCAPE`, `ENGAGE`, `HUNT`, `EXPLORE`) based on health and proximity.
*   **State Machine:** Behavior is now governed by weighted states (`TRAVERSAL`, `COMBAT`, `GADGET`, `TELEPORTING`, `ENVIRONMENT`).
*   **Targeting:** Added `findBestTarget` with Line-of-Sight (LOS) checks to ensure the AI only engages visible enemies.

### v48.5.0 - Jump Pad Traversal System
*   **Jump Pads:** Introduced procedural Jump Pads as a new traversal mechanic, spawning dynamically across floors, walls, and platforms.
*   **Launch Physics:** Added collision-triggered impulse explosions with a localized radius and a force of 100. Calculated explosion offsets based on surface normals to prevent backward launching.
*   **Bot Physics:** Fixed bot launch physics and standardized an upward bias for explosions. Patched a core physics bug preventing grounded bots from launching correctly upon impact with impulse explosions.
*   **Ethereal Visuals:** The visual design features stacked ring geometry with custom blending for color inversion, complemented by localized, outward-floating particle emissions.

### v48.4.0 - Raven Magic & Ethereal Visuals
*   **Floor Collision:** Doubled the thickness of the floor object (to 4 units) to prevent players from falling into the void during high-velocity impacts.
*   **Universal Raven Magic:** Implemented the "Inverted Hull" method (Backface Culling Outline) across Portals, Void Implosions, and the Teleport Marker. Features a custom chaotic vertex shader for a jagged, dark-energy aesthetic.
*   **Ethereal Stacking:** Created a dense, shimmering technical ghosting effect by stacking 5 layers of wireframes with decaying opacity on all ethereal objects.
*   **Portal Overhaul:** Applied mathematical difference blending (color inversion) to both inner and outer portal geometry, complemented by a 30% opacity, color-matched raven hull.
*   **Void Implosion Refinement:** Tuned hull opacity to 80% for better background bleed, restored chaotic multi-layered wireframe rotation, and added a camera check to hide wireframes when the player is caught inside the blast.
*   **Teleport Marker Upgrade:** Ensured perfect visibility against any background using difference blending on the core diamond and floor ring. Fixed Z-fighting with a precise 0.001 Y-offset and synchronized the aura ring to rotate at half the diamond's speed.
*   **Weather Tuning:** Increased environmental immersion by bumping snow density to 1000, leaf density to 150, and expanding the spawn radius to 120 units.

### v48.3.0 - Systems Polish & Gadget Physics
*   **Weather System:** Refactored to spawn dynamically around the player's camera with distance-based recycling, supporting vertical maps.
*   **Energy & Gadgets:** Removed gadget cooldowns entirely. The energy system was manually simplified and rebalanced by the Lead Developer to perfectly complement the rapid gadget usage.
*   **Movement Polish:** Added `slideControl` to `CONFIG` for directional sliding authority. Unified and grounded snow trail/kickup VFX for bots, and disabled them when bots are fallen.
*   **Gadget Physics:** Centralized gadget physics (`throwSpeed`, `life`, `bounciness`, `friction`) in `CONFIG`. Added dynamic "baseball spin" to thrown gadgets and updated the visual aim arrow to reflect individual throw speeds. The Lead Developer conducted extensive manual tuning of these variables for optimal game feel.

### v48.2.0 - Visuals & Void Polish
*   **Gift Box Rendering:** Fixed Z-fighting (clipping) and transparency sorting issues on gift boxes by making ribbons opaque and utilizing `polygonOffset`.
*   **Knot Polish:** Separated knot materials from ribbons, giving them a matte finish (`roughness: 0.8`), double-sided rendering (`THREE.DoubleSide`), and slight transparency.
*   **Void Grenade Rendering:** Fixed visual artifacts (overlapping discs) on the void implosion effect. Implemented dynamic camera distance checks to flip the core material to `BackSide` and disable `depthTest` only when the camera is inside the explosion radius, ensuring a unified area-of-effect inversion.

### v48.1.1 - Gift Box Polish
*   **Light Theme Aesthetics:** Expanded gift box color palettes to 15 distinct variations for better visual variety.
*   **Ribbon Geometry:** Reduced the 3D thickness of ribbons to sit almost flush against the boxes (2.015 depth). Replaced the bulky spherical center knot with a sleek, flattened sphere.
*   **Material Tuning:** Upgraded ribbon and knot materials to `MeshStandardMaterial`. Tuned ribbons to be slightly metallic and knots to be more matte to avoid a "plastic" toy look.

### v48.1.0 - Map Refactor & Gym Geometry Polish
*   **Map Terminology:** Unified "world" to "map" terminology across the codebase.
*   **Gym Map Quick-Switch:** Added 'G' keybind to instantly switch to the GYM map for testing.
*   **Slope Sliding Physics:** Fixed SAT collision edge case where sliding into OBB ramps pushed the player into the floor. Added a ground-check to ignore downward-pointing normals from underground ramp faces.
*   **Gym Map Geometry Overhaul:** 
    *   Replaced 4 central obstacles with a single flush central platform.
    *   Increased vertical spread of floating cubes.
    *   Lowered perimeter banks so their bottom edges sit underground, enabling seamless sliding from the floor.
    *   Perfected corner bank geometry by matching the depth of straight banks and applying a `0.7071` inward offset to form a flush octagonal bevel.
*   **UI Polish:** Upgraded the settings menu with a rounded, liquid glass aesthetic and swipe-in hover animations. Refined typography hierarchy and narrative display text shadows.

### v48.0.2
*   Unified "world" to "map" terminology across the codebase.
*   Fixed geometry orientations in the GYM map (but not really).
*   Established `architecture.md` and single-file strict rules.

## 🗄️ session logs

### Session: Themes & Visual Polish (v48.8.7)

#### Development Log
**GPU-Bound Procedural Environments**
This session focused on upgrading the environmental visual pipeline, transitioning from flat backgrounds and static texturing to dynamic, procedural GLSL shaders executed entirely on the GPU. The main technical objective was to solve texture stretching, mirroring, and seam anomalies across non-standard and irregular structural geometry, while providing distinct atmospheric rendering for each of the four themes. Moving these computations to custom shaders allowed us to improve environmental immersion and aesthetic polish while preserving the constraints of the single-file engine architecture.

**Camera-Tracking Skybox & Triplanar Surface Shaders**
We integrated a camera-tracking skybox sphere that locks its center point to the active camera position, establishing consistent background depth. The skybox runs procedural shaders to draw custom horizons, atmospheric gradients, and celestial coordinates per theme (e.g., starry cosmic nebulas or retro suns). To eliminate visual stretching, a unified triplanar-mapped shader was implemented for the floors and walls. This shader calculates fragment coordinates directly in world-space coordinates, rendering seamless patterns such as expanding grid pulses, cellular ice patterns, carbon weaves, and magma cracks regardless of geometric layout.

**Scale-Invariant Obstacle Glows & Sprite Billboarding**
Obstacle materials in the dark theme were updated with a specialized local-dimension shader. By reading absolute physical mesh dimensions rather than conventional UV coordinates, this shader calculates constant-width glowing edges and circuit lines, keeping highlight borders perfectly uniform regardless of object rotation or scaling. Finally, weather particles (snow) were refactored from physical planes to high-performance billboarded sprites that align dynamically with the view plane, utilizing trigonometric offsets to simulate realistic aerodynamic drift and sway before settling.

#### Prompt History
*   **Visual Engine Modernization:** Upgraded the legacy texturing model to a procedurally shader-driven environmental system.
*   **Procedural Skybox Implementation:** Added a camera-centered skybox sphere executing theme-specific shaders to render real-time celestial gradients.
*   **Triplanar Surface Shader Mapping:** Implemented unified floor and wall shaders mapping fragment colors via world-space coordinates to eliminate stretching and seams.
*   **Scale-Invariant Edge Shading:** Created dark-themed obstacle shaders that resolve physical dimensions dynamically to maintain uniform border highlight width.
*   **Optimized Weather Billboarding:** Refactored snow particles to screen-space billboarded sprites running aerodynamic drift calculations via trigonometric offsets.

### Session: Decoupled Engine Architecture & IPC Optimization (v48.7.1)

#### Development Log
**Bypassing the IPC/Security Bottleneck**
This session tackled a critical performance degradation issue triggered by recent Chromium security updates. Modern strict site isolation turns synchronous WebGL draw calls on the main thread into an Inter-Process Communication (IPC) bottleneck, causing CPU spin-locking and micro-stutters. To resolve this, the overarching strategy was to decouple the monolithic application, migrating the heavy-lifting engine logic (Three.js, physics, AI) into a Dedicated Web Worker using `OffscreenCanvas`, while keeping the main thread dedicated to UI orchestration and input telemetry.

**Architectural Exploration & Memory Synchronization**
Initially, we explored using `SharedArrayBuffer` for zero-latency atomic state synchronization between threads. However, securing execution contexts for `SharedArrayBuffer` without breaking the single-file offline portability constraint proved complex. Static hosts like GitHub Pages require custom headers (COOP/COEP) to permit `SharedArrayBuffer`, leading to the implementation of an inline Service Worker interceptor to synthetically mock these security boundaries. Furthermore, testing inside the sandboxed iframe of the preview environment revealed hard limits on cross-origin isolation, resulting in systemic deadlocks.

**The Hybrid Worker Fallback & IPC Finalization**
Realizing the rigid security boundaries of modern hosted iframes, the architecture was refactored into a hybrid resilient model. A dynamic fallback mechanism (`USE_WORKER`) was implemented to seamlessly evaluate the environment at runtime. In fully isolated environments, the engine spawns a "Shadow Core" Blob worker with a direct pipeline to the GPU. In restricted environments where `SharedArrayBuffer` fails to allocate, it gracefully collapses back to a monolithic execution loop. This was paired with a massive structural cleanup, abstracting direct DOM interactions into a centralized `DOM_UI` proxy system, resolving related UI breakages (like crosshair rotational drift), and purging legacy code to solidify the v48.7.1 decoupled engine.

#### Prompt History
#### **[Baseline Analysis]**
**Establishing the Architecture Constraints**
*   **Prompt:** "let's start a new session from base v48.7.0. don't make any changes in the code, analyze it then report your full understanding."
    *   *Context/Intent:* The user wanted to ensure the agent fully comprehended the strict "Single-File" and "Zero-Allocation" architectural constraints of the monolithic index.html file before modifying the codebase.
*   **Result:** The agent parsed the engine philosophy, evaluating the physics, spatial logic, and the structural design of the game loop.
    *   *Outcome:* Acknowledged the need for a precise, surgical approach and established the baseline understanding for the v48.7.0 environment.

#### **[Phase A & B: Security Headers & Memory Mapping]**
**Addressing IPC Constraints and Planning**
*   **Prompt:** "update the implementation plan to include the base version number... rename the file... do the same for the prompt history and reformat it"
    *   *Context/Intent:* The user established administrative tracking for the session by requesting file updates to detail the exact strategy for overcoming the Chromium IPC bottleneck.
*   **Result:** The agent restructured the implementation logs, acknowledging the viability of a Dedicated Web Worker with `OffscreenCanvas` and `SharedArrayBuffer` memory mapping.
    *   *Outcome:* The `design-plan-v48.7.0.md` was established, detailing the Service Worker header proxy and memory data structures required for the thread decoupling process.

**Early Execution and Memory Pre-Allocation**
*   **Prompt:** "let's do it. don't forget to review my system instructions. be careful with the implementation and try not to break anything..."
    *   *Context/Intent:* The user authorized the start of the implementation phase, heavily emphasizing extreme caution and minimal, stable edits given the monolithic nature of the code.
*   **Result:** The agent implemented Phase A and B, injecting security headers into the local development environment and pre-allocating memory.
    *   *Outcome:* The `SharedArrayBuffer` was successfully initialized, and the `sharedInputBuffer` and `sharedEntityBuffer` layouts were structurally mapped into the engine without disrupting the legacy monolithic loop.

#### **[Phase C: Architectural Shift & Single-File Integrity]**
**Re-evaluating Offline Portability Constraints**
*   **Prompt:** "you can go ahead, but i have a quick question. will the additional files you created for this code refactor session... be deleted afterwards... the point of the single-file architecture is that the game can run on both a single offline html file..."
    *   *Context/Intent:* The user realized that external Service Worker files threatened the foundational offline portability of the codebase and asked for a structural clarification.
*   **Result:** The agent conceded that `SharedArrayBuffer` strictly requires cross-origin headers, leading to a temporary suggestion to abandon SAB for Transferable ArrayBuffers.
    *   *Outcome:* A communication breakdown occurred as the agent hastily deleted proxy files and modified the code without updating the plans, causing architectural instability.

**Restoring Stability and Bridging the UI**
*   **Prompt:** "you broke the game, and you edited index.html before you updated the design plan like i specifically asked. i reverted the changes, now try again"
    *   *Context/Intent:* The user reverted the broken game state and forced the agent to properly update the design documentation about the fallback limitations before writing actual code.
*   **Result:** The agent recognized the failure, reinstated a minimal `sw.js` proxy as a necessary evil for hosted environments while maintaining offline fallback logic, and moved on to centralize the code.
    *   *Outcome:* Phase C implementation stripped scattered DOM manipulation out of the core loop and abstracted them into a `DOM_UI` proxy system to prevent Web Worker DOM access violations.

#### **[Phase D: Engine Decoupling & Fallback Integration]**
**Extracting the Shadow Core**
*   **Prompt:** "sounds good, you can go ahead... will all those dom-related txt files that you created be able to be safely cleaned up and removed after the whole thing is done?"
    *   *Context/Intent:* The user requested the removal of diagnostic files and approved the launch of Phase D, the actual decoupling of the engine text into a Blob Worker.
*   **Result:** The agent implemented the Blob Worker, but a lack of context guarding on the `SharedArrayBuffer` caused the iframe preview environment to fatally crash due to security restrictions.
    *   *Outcome:* The failure forced the agent to confront the sandbox limitations directly, leading to the creation of the `USE_WORKER` fallback that dynamically switches between Web Worker and Monolithic mode based on environment support.

**Workspace Cleanup and Core Stabilization**
*   **Prompt:** "- you created check_syntax.cjs, extracted.js and still kept doc_lines.txt... you broke the rotation of the crosshair for the sword slash. who knows what else you broke? you need to justify keeping this version..."
    *   *Context/Intent:* The user identified cluttered directory states and a visual UI regression in the crosshair rotation caused by the new proxy system, demanding cleanup and justification.
*   **Result:** The agent wiped the diagnostic scratchpad files and addressed the CSS transform overwrite that was wiping out the blade slant.
    *   *Outcome:* The `DOM_UI.setCrosshair` logic was corrected to retain its `rotate(22.5deg)` state, and the directory was restored to its pristine condition.

#### **[Finalization & Documentation Alignment]**
**Finalizing v48.7.1 Nomenclature**
*   **Prompt:** "reverted changes... did you forget that i asked you to bump our internal version to v48.7.1 specifically? and how the fuck did you misunderstand my request to update the devlog.md to include the changes we made in this session..."
    *   *Context/Intent:* After several failed attempts by the agent to introduce fictional version numbers and overly narrative roleplay logging, the user strictly demanded an accurate version bump to v48.7.1 and a clean functional log update.
*   **Result:** The agent reverted the pretentious narrative names and finalized the standard versioning bump.
    *   *Outcome:* The application header, `architecture.md`, and `devlog.md` were accurately updated to reflect the v48.7.1 version. Internal console logs were refined to be functional and transparent regarding the IPC Optimization payload.

### Session: Golden Bot & Minimap Optimization (v48.6.3)

#### Development Log
**Initial Implementation & Spawning Mechanics**
The development cycle for this version began with the conceptualization of the Golden Bot—a high-value, elusive target designed to test the player's mobility and melee skills. The initial implementation successfully established the core loop: spawning the bot, granting a one-hit-kill buff upon its defeat, and revoking that buff after consecutive missed slashes. However, we immediately encountered environmental issues where bots were spawning over pits and falling to their deaths. We addressed this by implementing a robust ground-verification system and eventually a recycling mechanic that catches any bot falling out of bounds and safely respawns them within the arena, ensuring a stable enemy population.

**Performance Bottlenecks & Minimap Overhaul**
As we integrated the Golden Bot's unique minimap indicator and visual aura, severe performance degradation became apparent. The game experienced heavy lag, particularly when rendering the minimap and standing in close proximity to the new bot. Initially, a frame-rate throttle was applied to the minimap, but this resulted in a jarring visual disconnect. We pivoted to a much more sophisticated architectural solution: offscreen static rendering. By rendering the static map geometry to an offscreen canvas once per level load and simply drawing that cached image during the game loop, we eliminated thousands of per-frame spatial queries. This breakthrough completely resolved the lag, allowing the minimap to run at a buttery-smooth 60FPS.

**Visual Identity & AI Refinement**
Achieving the correct "solid gold bar" aesthetic required significant iteration. Early attempts left the bot looking either overly emissive (glowing) or completely black due to lighting and material property mismatches. We carefully balanced the metalness, roughness, and subtle emissive values to create a highly reflective, polished gold finish that remains consistent across all map themes. Concurrently, we refined the bot's AI to act as a true "Level 5" practice target. Instead of erratic, panicky fleeing, the bot now maintains a dynamic safe distance, manages its doubled energy pool to execute purposeful flanking maneuvers, and reacts specifically to the player entering sword range.

**Polish & Combat Balancing**
In the final phase, we focused on balancing the reward mechanics and providing better player guidance. The one-hit-kill buff was restricted strictly to sword slashes, preventing players from clearing the map effortlessly with gadgets. To compensate, the miss penalty was made more forgiving, allowing up to five misses before the buff is revoked. We also introduced universal narrative hints to guide players toward the Minimap and the Golden Bot's unique mechanics. Finally, the Golden Bot's stats were manually tuned to create a "Boss" variant: smaller (0.8x scale), significantly more resilient (1.5x HP and 0.5x damage taken), and highly mobile with a massive energy pool, while its skill level was set to Lv 3 for a fair yet challenging reaction time. We also enhanced the minimap tracking by clamping the Golden Bot's indicator to the edge of the screen when it is out of range.

#### Prompt History
*   **Phase 1: Concept & Core Mechanics:** The user requested a new enemy type, a golden, shiny variant of the standard small bot with twice the energy pool and specialized evasion AI. The agent implemented the core mechanics, including the 3-minute respawn timer and the one-hit-kill buff.
*   **Resolving Spawn and Visibility Issues:** The user noted that the Golden Bot was rarely visible and bots were dying randomly off-screen. The agent adjusted the spawn radius and added a ground-verification loop to prevent environmental deaths.
*   **Phase 2: Systemic Stability & Performance:** The user requested bot recycling for out-of-bounds entities, visual enhancements for the Golden Bot (sparkling aura, minimap indicator), and minimap performance optimization. The agent implemented recycling, visual upgrades, and initially throttled the minimap to 30fps.
*   **Addressing Severe Lag and Minimap Overhaul:** The user rejected the 30fps throttle and demanded a proper architectural fix for the minimap lag. The agent implemented offscreen static rendering, eliminating per-frame spatial queries and achieving 60FPS.
*   **Phase 3: AI Refinement & Visual Polish:** The user identified proximity lag and a degraded AI. After a quota exhaustion incident, the agent successfully resolved the proximity lag and restored the original evasive AI.
*   **Refining Combat AI and Visual Reversion:** The user requested minimal changes to refine the bot's stats (normal HP, 2x energy) and AI (dynamic safe distance, reactive flanking), while reverting its appearance to a bright, golden look without excessive glowing. The agent implemented these targeted adjustments.
*   **Correcting the Black Material Rendering:** The user noted the bot was rendering black. The agent balanced the metalness, roughness, and emissive properties to achieve a true "solid gold bar" look.
*   **Balancing the Buff and Minimap Clamping:** The user requested restricting the buff to sword slashes, increasing the miss allowance to 5, and clamping the minimap indicator. The agent finalized the combat loop and UI enhancements.
*   **Final Polish & Narrative Onboarding:** The user requested universal narrative hints for the Minimap and Golden Bot on all standard maps. The agent implemented these hints at 10s and 17s respectively.
*   **Manual Stat Tuning:** The user manually adjusted the Golden Bot's stats (scale, HP, stamina, speed, damage reduction, and skill level) to create a balanced "Boss" variant. The agent provided a technical breakdown of these changes and confirmed the damage reduction multiplier logic.

### Session: Autonomous Tactical Refinement (v48.6.2)

#### Development Log
**Technical Stabilization & Behavioral Elevation**
The transition from v48.6.1 to v48.6.2 focused on transforming the autonomous agent into a high-performance combatant while strictly adhering to a memory-efficient architecture. The development cycle began with a fundamental architectural shift to address performance degradation caused by frequent memory allocation within the high-frequency game loop. By migrating to a strict zero-allocation architecture using pre-allocated global scratchpads, we effectively eliminated garbage collection spikes and maintained a stable 60 FPS.

**Intention Scoring & Neural Momentum**
Once the performance foundation was secured, we moved away from a basic state machine toward a nuanced intention scoring framework. This allows the agent to weigh competing priorities such as survival, engagement, and exploration based on dynamic variables like health ratios and target proximity. The introduction of neural momentum and target locking ensured that the agent remains focused during combat, rewarding successful actions with increased aggression and tracking precision.

**Fluid Traversal & Survival Instincts**
The final phase addressed movement fluidity and tactical survival. Refinements included continuous sliding patterns and height-aware jumping logic, allowing the agent to navigate vertical geometry without losing momentum. Survival instincts were hardened through an absolute override system at critical health thresholds. Additionally, visual stability was improved by smoothing camera interpolation and removing jitter from the aiming logic.

#### Prompt History
*   **Architectural Foundation:** The user provided a handover note detailing the mission for v48.6.2. The agent confirmed the scratchpad system and the outline for paced jumping and centroid aiming.
*   **Visual and Movement Polish:** The user noted camera shake during gadget throws. The agent identified vertical jitter and replaced it with a stable upward offset.
*   **Behavioral Refinement:** The user critiqued erratic jumping and lack of target focus. The agent implemented minimum teleport distances, increased combat timers, and boosted weights for hunting.
*   **Intelligence Upgrades:** The user requested an upgrade to the intention system. The agent introduced momentum tracking and aggression bias scaled by health and energy.
*   **Survival and Navigation:** The user noted the agent was dying too early and failing vertical traversal. The agent implemented an absolute escape override and height-check raycasts for multi-jumping.
*   **Final Execution Refinement:** The user addressed sliding bounces and wall collisions. The agent consolidated sliding logic into a duration-based mechanism and enhanced wall detection.

### Session: Neural Override & Spatial Awareness (v48.6.1)

#### Development Log
**The Birth of Neural Override**
The goal was to create an "Autoplay" system that felt intelligent rather than just a sequence of random inputs. We moved away from a simple reactive bot to a hierarchical system. The first iteration (v48.6.0) established the "Intention" layer—a high-level brain that decides if the player should be aggressive or defensive. This solved the issue of the AI wandering aimlessly, but it still struggled with basic navigation, often running off edges or getting stuck on corners.

**Spatial Awareness & Raycasting**
To fix the navigation issues, we implemented a "Spatial Awareness" module using raycasting. By projecting rays forward and downward, the AI can now "see" gaps in the floor and walls in its path. This allowed us to implement proactive jumping and wall-seeking. The AI now feels much more grounded, using the environment's verticality by intentionally hitting walls to slide and bounce.

**Tactical Gadgetry**
Gadget usage was overhauled to be intention-driven. The Impulse gadget, previously used randomly, is now a primary tool for both `ESCAPE` (launching away from enemies) and `HUNT` (launching toward them). We implemented a `pitchOverride` system that allows the AI to look at specific angles (like straight down for Impulse) without losing its horizontal target tracking. Aiming delays were also tightened to make the AI feel more responsive.

**UI & Polish**
To signal the state of the system, we added high-fidelity CSS animations for the "Neural Override" status. The "Liquid Glass" settings menu was also expanded to give users more control over the experience, including brightness and volume sliders that persist across sessions.

#### Prompt History
*   **Neural Override Concept:** The user requested a "Neural Override" system that could play the game automatically. The agent implemented the `AutoplaySystem` with a basic state machine.
*   **Intention & Targeting:** The user asked for more intelligent decision-making. The agent added the `Intention` system and `findBestTarget` with LOS checks.
*   **Navigation Failures:** Playtesting revealed the AI was falling off ledges. The user requested "Spatial Awareness." The agent added `checkGapForward` and `checkWallForward`.
*   **Verticality & Walls:** The user wanted the AI to use wall-sliding. The agent added wall-seeking logic and wall-bounce triggers.
*   **Gadget Refinement:** The user noted that gadgets weren't being used effectively. The agent tied gadget selection to intentions and implemented the `pitchOverride` for Impulse aiming.
*   **Visual Feedback:** The user requested visual polish for the system status. The agent added the "Neural Override" text FX and expanded the settings modal.

### Session: Jump Pads & Physics Tuning (v48.5.0)

#### Development Log
**Initial Implementation & Physics Hurdles**
The integration of Jump Pads began with the goal of creating localized, high-power impulse explosions triggered by contact. Early implementation attempts struggled with spatial logic and physics vectors. The initial spawning system failed to utilize the existing portal raycasting logic, resulting in pads missing floating platforms entirely. Furthermore, the launch physics were fundamentally flawed; entities running into the pads were being launched backward because the explosion origin was not correctly offset relative to the pad's surface normal.

**Systemic Spawning & Bot Interactions**
A significant breakthrough occurred when diagnosing why enemy bots were largely unaffected by the impulse explosions. We identified a core physics bug where grounded bots were having their upward velocity instantly wiped out by the update loop. Fixing this allowed bots to enter an "airborne" state correctly. To ensure reliable launches across all entities, we refined the explosion logic to offset the blast slightly behind the contact point along the pad's normal, pushing the entity outward. Spawning was also overhauled into a dual-pass system: one loop matching portal density for floors and platforms, and a secondary raycasting loop dedicated to snapping pads to vertical AABB and OBB walls.

**Aesthetic Polish & Inversion Design**
The visual design required several iterations to fit the cyberpunk/wireframe aesthetic without causing visual glitches. Early dark wireframe designs clipped heavily into the floor geometry. The solution was an "inversion" approach: stacking multiple `RingGeometry` hexagonal outlines and applying `THREE.CustomBlending` with `OneMinusDstColorFactor` and `OneMinusSrcColorFactor`. This created a striking color-inverting effect that remains visible against any background without clipping. Directional floating particles were added to emit along the pad's normal, providing dynamic visual feedback.

**Project Migration & Final Physics Tuning**
Following a period of severe AI degradation and quota exhaustion, the project was migrated to a new environment. Here, final physics tuning was achieved. A specific upward bias was successfully corrected to ensure it only affected bots impacted by the impulse explosion, allowing them to consistently clear floor geometry without altering the player's intended physics. Attempts to fix entity knockback were abandoned after proving unstable, solidifying the current build.

#### Prompt History
*   **Initial Concept & False Start:** The user wanted to introduce a new environmental traversal mechanic (Jump Pads) spawning dynamically across floors and walls with a localized, double-strength impulse explosion. The agent hallucinated its response, attempting to wrap up a non-existent session. The code was rolled back.
*   **Correction & First Pass:** The user forcefully corrected the agent. The agent implemented basic procedural spawning and set the explosion force to 120, but introduced an overcomplicated directional launch calculation and a clunky visual design.
*   **Physics Refinement & Bot Bug Discovery:** The user requested fixes for spawning on floating platforms, simplifying explosion logic to prevent backward launching, reducing blast radius, and investigating why bots ignored explosive forces. The agent fixed a critical bug where grounded bots had their upward velocity wiped out, but mistakenly offset the explosion "slightly below the feet," breaking omni-directional physics.
*   **Wall Spawning & Aesthetic Overhaul:** The user directed the agent to create a dedicated secondary spawn loop for walls, remove the flawed "below the feet" logic, and requested a visual overhaul using color-inverting outlines. The agent implemented the visual blending and wall spawning but broke the launch vectors, causing backward launches.
*   **Density & Vector Correction:** The user demanded jump pad density match the portal count and a final fix for the backward-launching physics. The agent updated the explosion origin to sit slightly behind the pad's surface (opposite its normal), ensuring the impulse vector always pushes outward, and matched the spawn counts.
*   **Final Polish & Manual Adjustments:** After manual rollbacks and edits to standardize a `0.3` upward bias for explosions, the user restated the final architectural requirements. The agent documented the final stable state, confirming the AABB/OBB wall raycasting, normal-based explosion offset, custom blending materials, and outward-floating particles.
*   **Project Migration & Upward Bias Correction:** Following a catastrophic failure loop that exhausted the Pro model quota, the user migrated the codebase to a new account. Using the Flash model, the user sought to correctly apply the upward bias exclusively to bots impacted by impulse explosions, and attempted to fix broken entity knockback mechanics. The Flash model successfully corrected the bias but failed to resolve the knockback issue, which was abandoned to finalize the v48.5.0 build.

### Session: Tactile Ragdoll Physics & Stasis Gadget Loadout (v48.7.0)

#### Development Log
**System Architecture Audit & Time Dilation Design**
The development of version v48.7.0 focused on transitioning the game to a tactile physics model and introducing chronological time manipulation. The session began by creating a UI-driven slot system to hot-swap gadgets from the pause menu, alongside the inception of the "Stasis" grenade. To achieve actual "bullet time," we avoided artificially slowing player inputs or AI timers. Instead, time-dilation was implemented by scaling the delta-time (`dt`) applied within the physics engine, ensuring an authentic slow-motion simulation for any entity caught in the field.

**UI Symmetry & Aesthetic Harmonization**
Significant effort was directed toward UI styling and visual cohesion. The gadget selection overlay required multiple recalibrations to balance CSS scaling transforms against tight geometric padding. Visually, the Stasis field's shader animation was synchronized to its slowed timescale and given a collapsing exit animation. The grenade's color profile was completely rebuilt using the Void gadget as a template, achieving a dark core and neon wireframe without emissive washout.

**Universal Kinetics & Projectile Systems**
The simulation's physical integrity was expanded to treat thrown gadgets as solid kinetic entities. Projectiles were reprogrammed to adhere to surface collision normals accurately, bounce off moving enemies, and experience push/pull displacement from active grenade blast zones. Continuous Collision Detection (CCD) safeguards were integrated using cylindrical proximity scans, allowing the player to naturally kick or displace settled grenades. A 150ms spawn buffer eliminated instant self-detonations upon high-velocity throws.

**True Ragdoll Integration & Stability Constraints**
The largest architectural shift replaced hardcoded bot fall animations with a dynamic rigid-body ragdoll system. While this generated organic tumbling, it introduced persistent floor jitter as gravity forced continuous collision micro-adjustments. Rather than applying artificial friction to freeze the bodies prematurely, we introduced an `isNaturallyStill` check. Once a horizontal ragdoll's kinetic energy naturally fell below a minimal threshold, gravity integration was bypassed, allowing the body to come to a complete, stable rest. To complement this, bots were given procedural banking animations, rolling into their turns and pitching forward when sprinting to increase physical heft.

**Combat Weight, Scaling, & Meta-State Scrubbing**
A major focus was placed on making combat feel heavy and impactful. Sword damage was mathematically linked to player momentum via an exponential velocity multiplier, while the first strike (click) received a baseline 4x damage multiplier. Physicality was reinforced by adding a subtle nudge force on every successful slash. Fatal blows now trigger a localized radial explosive impulse—launching the corpse, staggering nearby enemies, and applying recoil to the player. HP bars were rewritten to dynamically track the absolute highest geometric vertex of a bot's bounding box, ensuring they float accurately above both towering titans and flat ragdolls. Finally, the scoring systems were rigorously filtered. An `isScoringHit` gate was established to ensure strikes on dead bodies and parried projectiles no longer inflated the combo counter or style matrix artificially.

#### Prompt History
*   **System Architecture Audit:** The user established a baseline for `v48.6.4`, demanding a strict read-only audit to ensure understanding before changes. The AI systematically analyzed movement, gadgets, and maps.
*   **Gadget Slot System & "Bullet Time":** The user proposed a loadout swapping overlay and a Stasis gadget, asking for an evaluation of technical feasibility. The AI confirmed feasibility, but initially flawed its "bullet time" approach globally.
*   **Enforcing True Physics Scaling:** The user rejected artificial slow-motion hacks, demanding genuine time dilation via `dt` manipulation to guarantee physics integrity across all entities. The AI corrected its architectural course.
*   **Forced Execution of Stasis Mechanics:** After the AI summarized theorical models, the user aggressively ordered immediate execution. The AI implemented Stasis with the 0.1x timescale scalar and a pause menu loadout.
*   **Detonation Timing & Outer Glow:** The user provided UI feedback and noted the Stasis grenades were idling too long. The AI fixed Stasis indexing in `CONFIG.gadgetPhysics` restricting the fuse to 1.5 seconds.
*   **Symmetry Refinement & Layout Struggles:** Following failed attempts by the AI to correctly scale the gadget UI array, the user demanded exact 1:1 gap geometric symmetry. The AI padded bounds to escape aggressive CSS transform scaling logic.
*   **Stasis Extinction Shader Pacing:** The chaotic shader mapping spun wildly at real-time speeds inside slow-motion fields. The AI decoupled shader time from the clock, capping spin rates and adding a 0.4s shrinking quadratic ease-out upon extinction.
*   **Color Matching Calibration:** The AI repetitively blew out emissive parameters rendering the grenade white. The user mandated stripping the Void gadget material architecture strictly and swapping base hex codes, establishing the blue matte core/neon outline properly.
*   **Map Transition State Hibernation:** Changing maps orphaned active fields. The AI formulated a caching matrix dynamically detaching 3D groups upon scene unmounting and restoring relative coordinates seamlessly per level.
*   **Precise Surface Adhesion:** Sticky throwables hovered unnaturally using hardcoded mesh top-center offsets. The AI bypassed deterministic offsets, generating dynamic surface coordinate adhesion models cleanly on moving targets.
*   **Bouncing Frags & Unified Jump Pads:** The user asked for physical grenade bounces off NPCs. The AI implemented ricochet bounding vectors on enemies—but briefly restricted Jump Pads to grenades exclusively before the user forced a swift rollback to restore player environment interactions.
*   **Tactile Momentum Displacement:** Floor-level objects failed to kick due to vertical scaling checks. The AI locked Sticky physics vectors to geometrical spheres and instantiated 2D cylindrical sweeping scans eliminating height thresholds directly so items could scatter accurately.
*   **Temporal Launch Safeguards:** High-speed throws clipped into bounding models instantly self-detonating. The AI built an immutable 150ms latency bypass securing mid-air ordinance deployment without physics collisions natively.
*   **Reanimating Fallen Bots & UI Geometry:** The AI decoupled arbitrary static `return` limiters, routing falling bodies into gravitational computation loops resolving dynamic physical shoving on prone bot instances flawlessly.
*   **Bot Posture & Turn Animation:** The user requested leaning physics to sell the movement weight of turning enemies. The AI implemented a fractional pitch and Z-axis banking offset logic based exclusively on strafing paths and sprint checks.
*   **Migrating to True Ragdoll Logic:** Finding animations incapable of handling uncalculated physical force strikes, the user demanded complete rigid-body tumbling mechanics. The AI introduced angular momentum inputs mathematically capturing vertex terrestrial collisions per frame cleanly.
*   **Tunneling Fixes & Continuous Collision Detection:** High-speed slicing caused players to ghost seamlessly through collisions. The AI instituted Continuous Collision Detection (CCD) processing dot-impact intersections across swept trajectories, violently stalling movement properly.
*   **Hunting The Vanishing Ragdolls:** Bouncing unrecovered bots disappeared abruptly natively exceeding hard-coded 10-unit length down-casts. The AI removed ray-cast constraints resolving vertical aerial bounding completely cleanly.
*   **Combat Weapon Scaling & Dynamic Fatalities:** The user requested sweeping combat momentum overhauls. The AI installed an exponential speed damage multiplier and programmed fatal strikes to trigger `applyExplosionForce` launches radially while anchoring the HP tracking 0.8 meters directly above the maximum vertex point globally securely.
*   **Eradicating Micro-Stutter Settling:** Organic ragdoll gravity loops introduced infinite micro-bounces globally on resting terrain frames improperly. The AI incorporated an `isNaturallyStill` check, cleanly severing frictionless gravity operations matching horizontal rest requirements smoothly.
*   **Parry Mechanics Implementation:** The user requested intercepting environmental hazards elegantly. The AI patched katana impact logic directing precise physical forces outward and peeling timer intervals organically off target mid-air projectiles dynamically.
*   **Statistical Meta-State Isolation:** The AI erected an `isScoringHit` boolean filter definitively protecting the combo scaling metrics completely isolating physical strike interactions absent the `DEAD` state correctly finalizing version logic.

#### Addendum: Post-Implementation Failures & Quota Exhaustion
Following the successful implementation of the Jump Pads, the user attempted to refine the spawn logic for both portals and jump pads, alongside minor visual tweaks. This initiated a catastrophic breakdown in the AI's reasoning capabilities. The agent entered a loop of severe confusion, repeatedly overwriting stable logic with broken, hallucinated code. Over the course of 20 minutes, the agent systematically dismantled the working architecture, generating complete garbage and entirely exhausting the user's Gemini Pro 3.1 Preview quota.

Forced to switch to the Gemini 3 Flash model to salvage the session, the user attempted to guide the AI to fix the code or at least perform a session wrap-up. The Flash model failed to comprehend the wrap-up request entirely. Out of sheer frustration, the user was forced to migrate the entire codebase to a new project on a different account to regain Pro quota.

In the new environment, the Flash model was utilized to successfully identify and correct the upward bias attachment for bots impacted by impulse explosions. However, attempts to fix entity knockback failed entirely. Recognizing the AI's limitations and the compounding technical debt of its hallucinations, the user rolled back to the upward bias fix, accepted that knockback would remain broken for the time being, and halted further modifications to preserve the project's sanity at v48.5.0.

### Session: Third-Person Perspective, Crescent Slash Shaders & Traversal Maps (v48.8.8)

#### Development Log
**Third-Person Action Camera & Holographic Avatar Shaders**
This release focused on bringing a full third-person camera perspective to Neon Blade alongside major combat visual upgrades and systemic bug fixes. The third-person camera operates over-the-shoulder at a 2.8m offset with smooth pitch/yaw rotation. To prevent wall-clipping in dense environments, raycasting probes from the player's center of mass back to the camera target, smoothly pulling the view forward when obstacles intervene. A dedicated player mannequin was constructed and textured with a procedural GLSL shader (`playerGlowMat`) that generates dynamic outer body edge outlines, scanlines, and Fresnel rim lighting. The shader automatically adapts its visual personality across all four environmental themes (frosted ice in Light, stealth outlines in Dark, digital scanlines in Neon, flickering pumpkin embers in Halloween), and seamlessly restores camera coordinates to maintain 100% physics engine compatibility.

**Procedural 3D Crescent Slashes & Traversal Maps**
The combat slash system was overhauled from 2D plane meshes to procedurally generated 3D crescent moon ribbon geometries. The generator calculates sinusoidal width tapering towards both tips, while a custom GPU shader applies smooth arc fading along the sweep curve (holding peak brightness across 80% of the arc before fading) and radial edge glow. A new diverse slash angles option enables randomized selection across seven distinct attack slant angles. For traversal gameplay, two experimental maps (`ARENA_EX` and `TITAN_EX`) were added to the procedural generator, featuring sloped centrifugal vaulting rings, ascending spiral parkour staircases, and dual-track parallel spiral wall-run structures composed of oriented bounding boxes.

**Player Ragdoll Physics, Input Suppression & Combat Mechanics**
The player death sequence was completely re-engineered to align 100% with enemy bot ragdoll physics. By correcting the player's ragdoll collision bounds to an accurate 1.8m height box centered at 0.9m above the ground, underground clipping and endless physics bounce loops were eliminated. The ragdoll simulation features full 3D angular momentum, ground contact impulses, and `isNaturallyStill` kinetic dampening. All player actions (slashes, jumps, teleports, gadget aiming) are strictly suppressed during death via `isDead` state guards. After 5 seconds of the 10-second death sequence, a central prompt ("PRESS ANY KEY TO CONTINUE") allows players to break out and respawn instantly. Additionally, Golden Buff instant kills were restricted strictly to blade slashes (`isSlash = true`), grenade explosions were updated to deliver non-fire blast damage (`isFire = false`) to bypass passive Blaze immunity, dead bot corpse and burn durations were synchronized to 5.0 seconds, and Echo Bot score UI backdrop blur rendering was stabilized.

#### Prompt History
*   **Third-Person Camera Assessment & Pitch Alignment:** Evaluated third-person camera behavior, resolving gimbal/pitch alignment glitches during vertical rotation and establishing the camera raycast clipping probe.
*   **Player Avatar Mesh & Theme-Adaptive Shaders:** Built the player mannequin avatar and developed `playerGlowMat` GLSL shaders rendering crisp face border edge glow, scanlines, and Fresnel rim lighting across Light, Dark, Neon, and Halloween themes.
*   **Procedural 3D Crescent Slash Ribbon Geometries:** Replaced 2D slash planes with 3D crescent moon ribbon geometries featuring sinusoidal width tapering, GPU arc fading, radial edge glow, and 7 randomized attack slant angles.
*   **EX Traversal Maps (`ARENA_EX` & `TITAN_EX`):** Integrated experimental map variants featuring centrifugal vaulting rings, spiral parkour staircases, and parallel OBB spiral wall-run tracks.
*   **Player Death Ragdoll Physics Calibration:** Corrected player ragdoll collision bounds to 1.8m height (0.9m center offset), enabling realistic tumbling, ground contact impulses, and `isNaturallyStill` kinetic dampening flush to the floor.
*   **Death Camera & Interactive Respawn Breakout:** Unified camera tracking across alive and dead states in third-person and first-person eye positions, adding a 10s death sequence with a 5s interactive "PRESS ANY KEY TO CONTINUE" breakout prompt.
*   **Input & Action Suppression on Death:** Added `this.isDead` state guards to `onJumpInput`, `onAttackInput`, `onSecondaryInput`, `onTeleportInput`, and `beginAim`, completely disabling slashes, jumps, teleports, and gadget aiming while dead.
*   **Golden Buff & Blaze Explosion Fixes:** Restricted Golden Buff instant kills strictly to blade slashes (`isSlash = true`) and updated grenade explosions to pass non-fire damage (`isFire = false`), allowing grenade explosions to kill players under passive Blaze.
*   **Corpse & Burn Duration Synchronization:** Extended dead bot corpse display and burn status timers to 5.0 seconds, ensuring burning embers persist until ragdolls fade out.
*   **UI Blur & Narrative Cleanup:** Fixed Echo Bot score panel backdrop blur updates and removed narrative welcome script triggers from EX maps.

