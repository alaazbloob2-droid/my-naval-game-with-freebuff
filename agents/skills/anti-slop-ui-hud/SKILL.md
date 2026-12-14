---
name: anti-slop-ui-hud
description: Strictly eliminates generic AI/SaaS UI, plastic default lighting, and primitive 3D placeholder models. Enforces authentic, cohesive 3D game visuals, diegetic HUDs, procedural surface detail, and tactile game feel. Always invoke before writing or editing UI, HUD, shaders, materials, lighting, or 3D scene code.
---

# Anti-Slop 3D Game & HUD Standard

## 1. Banned "AI Slop" UI & HUD Patterns
Never generate generic web-app or AI-template aesthetics inside a 3D game:
- **No SaaS Gradients or Glassmorphism:** Strictly ban purple/indigo/blue web gradients, `backdrop-filter: blur()` frosted cards, rounded SaaS modals, and heavy drop-shadow grid boxes.
- **No Default Neon Cyberpunk:** Do not default to glowing cyan/magenta `box-shadow` borders or dark `#0f172a` Tailwind-style cards unless the user explicitly asks for cyberpunk.
- **No Emoji Icons:** Never use Unicode emojis (`❤️`, `🛡️`, `⚔️`, `⚙️`, `🏆`, `💰`) anywhere in the HUD, menus, or buttons. Always render crisp inline SVGs, Canvas vector paths, or geometric primitives.
- **No Text Walls or Tutorial Paragraphs:** Never place multi-sentence explanations, lore paragraphs, or cluttered control cheat-sheets on the gameplay screen. Keep labels to 1–3 words maximum.
- **No Generic System Fonts:** Never fall back to plain `Arial`, `Inter`, or default browser serif/sans-serif stacks for game titles or HUD counters.

## 2. Required Game-Native UI & HUD Architecture
- **85%+ Clear Viewport:** Keep at least 85% of the screen completely unobstructed during active gameplay. Anchor minimal telemetry tightly to screen corners using safe-area padding.
- **Diegetic & World-Space First:** Whenever possible, display health, ammo, charge, or interaction prompts directly on the 3D character, weapon, vehicle, or world object (e.g., glowing vents, segmented armor bars, floating 3D target brackets) rather than floating HTML boxes.
- **Zero-Jitter Tabular Numbers:** Apply `font-variant-numeric: tabular-nums` and fixed-width containers to all rapidly updating numbers (speed, ammo, timers, score, health) so digits never shift horizontally.
- **Custom Dynamic Reticles:** Build purpose-built Canvas or SVG crosshairs that react to gameplay (expanding with movement/recoil, tightening on aim, flashing crisp hit-markers on impact) instead of a static `+` symbol.
- **Input-Complete Menus:** Every menu button and selector must support touch tap, mouse hover, keyboard (`WASD`/`Arrows` + `Enter`/`Esc`), and gamepad focus states with immediate visual snap feedback (`80ms–120ms` transitions) and synthesized audio click ticks.
- **Responsive Mobile & Desktop Controls:** On touch devices, render clean, low-opacity custom SVG virtual thumbsticks and action buttons in the lower corners that never block the center sightline.

## 3. Banned 3D Visuals & Geometry Slop
- **No Raw Primitive Placeholders:** Never ship single untextured `BoxGeometry`, `SphereGeometry`, `CylinderGeometry`, or `CapsuleGeometry` meshes as finished characters, enemies, weapons, trees, vehicles, or buildings.
- **No Flat Plastic Materials:** Never leave `MeshStandardMaterial` at default `roughness: 0.5` and `metalness: 0.0` with solid flat hex colors.
- **No Sterile Void Lighting:** Never light a scene with a single pure `#ffffff` `AmbientLight` or leave the background as solid pitch black `#000000` or pure white `#ffffff`.

## 4. Required 3D Art Direction, Lighting & Atmosphere
- **Cohesive Color Hierarchy (60-30-10 Rule):** Establish a strict 3-tier palette before building assets: 60% muted environment/ground tone, 30% secondary structural/architectural tone, and 10% high-contrast accent color reserved strictly for player focal points, hazards, and pickups.
- **Cinematic Tone Mapping & Color Space:** Always configure `renderer.toneMapping = THREE.ACESFilmicToneMapping`, `renderer.toneMappingExposure = 1.0` (tuned to scene brightness), and `THREE.SRGBColorSpace` output.
- **Three-Tier Atmospheric Lighting:**
  1. **Sky/Ground Bounce:** Use a `HemisphereLight` with distinct sky and warm/cool ground bounce colors so shadows are richly tinted rather than dead black.
  2. **Key Directional Light:** Use a primary `DirectionalLight` with soft shadows (`PCFSoftShadowMap`, `2048x2048` shadow map size, tight shadow camera frustum, and tuned `shadow.bias` to eliminate shadow acne).
  3. **Rim/Accent Separation:** Add subtle rim lighting or local point lights on interactive objects so silhouettes pop cleanly against backgrounds.
- **Depth Fog & Sky Integration:** Always add `THREE.FogExp2` (or distance `Fog`) whose color seamlessly matches the horizon gradient of the sky dome/background so distant geometry fades naturally into atmosphere.
- **Procedural Surface Detail (No Blank Surfaces):** Generate offscreen `<canvas>` procedural textures (perlin/simplex noise, brushed metal grain, stone grit, panel seams, or wear gradients) and plug them into `map`, `roughnessMap`, and `bumpMap` so every surface catches light organically.

## 5. Multi-Part 3D Asset & Animation Construction
- **Silhouette-First Hierarchical Models:** Build every character, enemy, vehicle, and hero prop as a structured `THREE.Group` with logical child pivots (`torso`, `head`, `leftArm`, `rightArm`, `wheels`, `turret`) using layered geometry, chamfers/bevels, and contrasting material zones (matte hull, metallic joints, emissive core).
- **Grounded Contact & Scale:** Ensure every grounded object sits flush on terrain height (`y = getTerrainHeight(x, z)`) with zero floating gaps, and enforce consistent real-world unit scale (`1 unit = 1 meter`).
- **Procedural Secondary Motion:** Never leave characters or props frozen like statues. Animate continuous subtle motion driven by `deltaTime`:
  - Idle breathing/hover bobbing and banking into turns.
  - Footstep/stride cycles synced to movement velocity.
  - Weapon/turret recoil kickback and spring recovery on fire.
  - Wind sway on foliage, flags, or antennae.

## 6. Mandatory Game Feel, Physics & Audio Polish
- **Frame-Rate Independent Loop:** Clamp `deltaTime` (`Math.min(dt, 0.05)`) so physics, movement, and cooldowns never explode on frame drops or tab switches.
- **Tactile Impact Feedback ("Juice"):** Every collision, damage event, jump landing, or projectile hit must trigger at least three simultaneous responses:
  1. Directional camera trauma/shake with exponential decay.
  2. Burst particles (sparks, dust puffs, debris chunks) scaled to impact force.
  3. Emissive flash or brief hit-stop/scale punch on the struck target.
- **Procedural Web Audio SFX:** Synthesize clean, responsive sound effects via the Web Audio API (filtered noise bursts for impacts/explosions, frequency-swept oscillators for jumps/lasers/engines, crisp clicks for UI) unlocked on first user gesture, with a clean mute toggle in the corner HUD.

## 7. Pre-Completion Self-Audit Checklist
Before concluding any task, inspect the code and live preview against these checks:
1. Are there any glassmorphism cards, purple gradients, pill buttons, or emojis anywhere in the UI? If yes, replace immediately.
2. Are any characters, enemies, or props still single primitive shapes without sub-parts or surface texture? If yes, rebuild them as multi-part articulated groups.
3. Does the scene have directional shadows, hemisphere bounce light, ACES Filmic tone mapping, and horizon-matched fog? If no, add them before finishing.
