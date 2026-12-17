# ABANDONED WARD

A single-file, offline-playable first-person horror shooter that runs in any modern browser. You are a body-camera operator searching an abandoned hospital ward for archive documents while infected patients hunt the corridors.

![Gameplay](assets/gameplay.png)

## Play it

**No install, no build, no server.** Open `index.html` in a browser — desktop or phone.

- Desktop: `WASD` move · move the mouse or use `←` `→` to look (no click needed) · `Space` fire · `R` reload · `E` interact · `F` flashlight · `Shift` sprint · `Ctrl` crouch · `Esc` pause/resume (or close Settings)
- Phone: left on-screen stick to move, drag anywhere to look, fire/reload/light buttons bottom-right. Landscape is recommended but optional; dismiss the prompt to keep playing in portrait. Enter or exit fullscreen from Settings or the menu.

The whole game — engine, artwork, audio and the three.js runtime — lives inside one self-contained HTML file with no external requests. It works from a `file://` URL, so it can be dropped on a phone and played with no network at all.

## Side missions

Open **Side missions** under Start level. Both runs are available immediately. Follow the HUD bearing and distance to the next objective (or the stairs), then press `E` or tap **USE** at the amber console. An activated console turns green.

- **Blackout** — Restore the relays in Ward 02 (F1) and Sterile Prep (F2), then reach the northwest entrance within 60 seconds. Earn 200 XP and 150 credits.
- **Last Broadcast** — Activate the Security Room radio on F1. Stay within 3 m for 30 seconds while three waves of infected approach. Leaving range pauses transmission without losing progress. Earn 175 XP and 125 credits.

Pause and resume a mission in the same session. Reloading the page or starting another run ends it. Rewards go to your profile, where your best completion time for each mission is kept. Missions never touch your campaign checkpoint.

## What's in it

- **Campaign** across three wards (Admissions, Quarantine, Night Protocol) with two hospital floors, a usable stairwell, three recovered evidence files, visible open doors, medkits and a return-to-entrance objective.
- **Arena 3 × 3** — offline wave survival: first to 12 points or three minutes.
- **Arsenal of 14 weapons** — 11 base models (assault rifles, shotgun, revolvers, SMG, pistols, marksman rifles) plus 3 VIP models bought with ◈ credits. Each has its own capacity, reload time, power and handling.
- **Progression** — XP levels, credits, weapon purchases and four weapon skins persisted in `localStorage`.
- **Infected AI** — patrols the corridors while unaware, converges on gunshots and the last place they saw you, then chases when alerted. Hits are resolved per body zone: a headshot drops one outright, a neck hit starts a bleed-out, and shooting a leg puts it on the floor crawling. Deaths hand off to a physics ragdoll, and headshots throw flesh gibs.
- **Stairs & navigation** — Face the southeast stairs and press `E` or tap **USE**. Follow the handrails up to the Archive Wing or back down to Admissions. Both landings have level signs. The HUD arrow points toward the next turn, with the remaining route distance in metres. A compass strip under the floor name shows your heading. Reduce Motion replaces the climb with a short fade.
- **Movement & physics** — Acceleration and braking use separate curves with wall-hit damping. Hold `Ctrl` to crouch: the camera drops, movement slows, footsteps soften and weapon sway tightens. Each shot kicks the view with recoil that recovers. Ejected casings tumble, bounce and settle. Opening doors thumps the body camera and visibly swings the door in the canvas renderer.
- **Audio & feedback** — a low room-tone ambience bed shifts with floor and mode, footsteps are tuned to the surface underfoot, and a heartbeat rises when health is low. A red arc around the crosshair points toward whatever just hurt you.
- **Body-cam presentation** — rolling handheld camera, scanlines, timestamp overlay and a working torch.
- **Settings** — quality presets, bodycam toggle, room ambience toggle, reduce-motion toggle (on by default when the system asks for reduced motion), mouse sensitivity, gunshot volume, FPS readout, movable touch controls and a reset-progress button.

![Menu and arsenal](assets/menu.png)

## Architecture

The game is a single `index.html` with two classic inline `<script>` blocks and no module loader.

**Renderer.** A 960×600 logical raycasting viewport is the reference: the world is cast at 480 columns with a DDA raycaster, the floor and ceiling are rendered into an `ImageData` buffer, and sprites are depth-sorted against the per-column wall distance. When WebGL is available, a three.js (r149) scene draws the same world — walls, framed doors with visible swung-open leaves, furniture, stairs, fog, torch and enemies rebuilt from the game's own procedural skeleton poses — into an offscreen canvas layered above the 2D one. The 2D canvas then composites the HUD, decals and screen effects over it. If WebGL is missing or the context is lost, the same `render()` call falls through to the original canvas path, with depth-correct open doors, so the game never hard-fails on older devices.

**Weapon viewmodel.** The first-person weapon is real geometry, not a sprite: a separate three.js scene with its own camera, drawn after `clearDepth()` so it never clips into walls. Receivers, rails, stocks, handguards, magazines and sights are generated procedurally per weapon profile from a `profiles` table, then batched by material into a handful of draw calls. Hands and forearms are modelled too — palm, knuckles, fingers, thumb and sleeves — and repositioned per frame for recoil, reload, walk sway, breathing and body-cam roll. Spent casings are an instanced mesh with per-casing physics.

**Gameplay.** Everything else — movement, shooting, AI, ragdolls, doors, saves, audio, XP — is plain vanilla JavaScript with no dependencies.

```
index.html                     the entire game, ready for GitHub Pages
ABANDONED-WARD-Mobile-v9.html  identical standalone download
assets/gameplay.png            preview: in-game view
assets/menu.png                 preview: menu and arsenal
```

## Runtime requirements

- A browser with Canvas 2D. WebGL is optional (quality improves, but the canvas renderer is fully playable).
- `localStorage` for saves — the game still runs without it, just without persistence.
- No network access, fonts, CDNs or analytics.

## Notes

Original work built for this project. Enemy characters, weapons and environments are all procedurally generated from code; the UI is English-only. Sound is synthesised with the Web Audio API at runtime — no audio files are bundled.

If you remix this, the three.js library embedded in the file is MIT-licensed, © three.js authors.
