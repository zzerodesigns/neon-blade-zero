# Changelog: v49.5.0 to v49.7.6

## True Universal Sliding & Traversal Refinements (`v49.5.1` – `v49.6.0`)
The universal sliding system introduced in `v49.5.0` was hardened against edge-case geometry artifacts and smoothed across surface transitions:
*   **Slope & Seam Stabilization (`v49.5.1` – `v49.5.2b`):** Resolved steep-slope adherence stutters, floor-to-ramp seam jitter, wedge geometry conflicts, and unintended ceiling slide engagements on near-vertical or shallow-overhang contacts.
*   **Unified Posture & Trail Continuity (`v49.6.0`):** Unified third-person character lean across floor, slope, wall, and ceiling slides; smoothed ceiling transition snaps; anchored airborne trails cleanly to player posture; and added feathered audio/visual slide fadeouts.
*   **Collision & HUD Polish:** Added grounded wall-graze protection, JumpPad single-pass trigger hardening to prevent double-impulses, and a live `SPD` speedometer readout (`#spd-display`) under Developer Options.

## Autoplay AI Overhaul & Player/EchoBot Parity (`v49.7.0` – `v49.7.2`)
Autonomous traversal, spatial awareness, and rival EchoBot combat rules were rebuilt from the ground up:
*   **Humanized Traversal & Pathing (`v49.7.0`):** Replaced snapped AI turns with natural smoothed camera sweeps; added active wall-slide and wall-jump pathing, stamina-aware sprinting and crouching, deliberate multi-jump chaining, wall-contact camera-whip fixes, and upfront GPU shader/VAO pre-compilation with pool warm-up to eliminate first-use hitches.
*   **Frontier Scouting & Mobility Routing (`v49.7.1`):** Introduced open-space frontier scouting with shoulder-width corner clearance, loop-anchor breaking so agents avoid getting stuck in circular routes, full-duration power sliding, periodic high-vantage vertical exploration, live Q teleport landing alignment, reactive counter-blink enemy chasing, steered Impulse gap-closing, and line-of-sight verified JumpPad/Portal routing.
*   **3D Impulse Solver & Combat Parity (`v49.7.2`):** Implemented a unified full-3D Impulse solver with per-tick windup angle planning, momentum-aware launches/jukes/reversals, staggered fall-breaking, and jitter-free air control. Synchronized rival **EchoBots** with the exact Player combat ruleset—sharing Golden Blessing charges (`6`-miss cap), up to 3 extra lives, 3.0s revive invulnerability shields, Winner Takes All score siphoning, predicted gadget throws, and separate traversal vs. combat Q teleports.

## Hybrid 2-Cascade Shadow Pipeline & IBL (`v49.7.5`)
Upgraded the lighting and shadow architecture for crisp local detail alongside full-arena static shadow coverage:
*   **Dual-Cascade Shadows:** Combined a follow-cam real-time directional shadow cascade (`dirLight`, `PCFSoftShadowMap`, `2048×2048`) with a pre-baked static arena depth map (`staticShadowTarget`) sampled across wide arenas with zero per-frame static rebuild cost.
*   **PMREM Sky Radiance & Zero-Allocation Updates:** Added procedural PMREM sky IBL radiance caching on theme changes and zero-allocation follow-cam directional light target tracking.
*   **Stylized Shadow Edge Rendering:** Introduced configurable Bayer halftone shadow edge dithering.

## Surface Polish, Shadow Continuity & Theme Tuning (`v49.7.6`)
Refined material response, shadow continuity across distances, and settings UX:
*   **4096×4096 Continuous Far-Shadow PCF & Cascade Blending:** Upgraded the baked static shadow map up to `4096×4096` with a continuous 4×4 box PCF filter, eliminated curvy/wiggly far shadow borders, expanded the near shadow frustum (`±64m`), and switched the near/far blend to preserve distant tower shadows without letting coarse far edges jut past crisp near borders. Restored `v49.7.5` floor-contact shadow bias (`-0.00006` / `0.015`) and added grazing-angle (`N·L`) self-shadow fadeout to eliminate corner-ramp horizontal acne bands.
*   **Floor Reflectiveness & Per-Block Material Variation:** Restored `v46.0`-style GGX specular and Fresnel floor reflectiveness alongside finer architectural grid lines across Light, Dark, and Neon floors while toning down Neon and Dark floor emissiveness. Added a 50/50 per-block surface finish split so half of Dark blocks gain higher specular sheen and half of Halloween blocks adopt a rougher matte rind, paired with richer randomized pumpkin tones and deeper Halloween atmosphere.
*   **Settings UI & Theme Order:** Placed the `+ LIGHTING/SHADOW` trigger button directly on the Brightness slider row with a polished dropdown card to toggle between **Halftone Dither** and **Crisp Solid** shadows, and updated the theme cycle sequence (`T`) to **Light → Halloween → Dark → Neon**.
