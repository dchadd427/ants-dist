# Changelog

Player-facing updates for **Ants & Uncles**.

## v0.24.4 — 2026-12-09

### 3D Models, Animations & Visuals
- **Noise-free shadows:** Replaced per-pixel random shadow rotation with deterministic Gaussian-weighted PCF filtering (plus a smooth circular disk filter for Snow, Overcast, Storm, Night, and Twilight) for clean shadow edges across every quality tier.
- **Ultra graphics preset:** Added **Ultra** quality alongside Low, Medium, and High, with crisp high-DPI rendering and 8x anisotropic texture filtering.
- **Swimmer Ant animations:** Fixed the dive disappearance glitch, lowered underwater swim and bridge-digging poses to match the 1998 snorkel-only and shovel-only silhouettes, and added distinct build (throw dirt) vs. remove (scoop dirt) animations and splash/dirt effects.
- **Combat & Fire Ant polish:** Snugged up the Combat Ant's rear belt and damped walk/carry lateral waddle while preserving foot-slip-free stride; scaled the Fire Ant's extinguisher up for clearer silhouettes.
- **Refreshed 3D art:** Updated the app icon, lobby renders, map previews, and mapmaker atlas with matching emerald dark-chitin mandibles.

### Gameplay, UI & Controls
- **2v1 Ping-Pong tutorial:** Enforced strict Worker A/B alternation and opposing knockback with a next-Worker beacon highlight and coaching toasts on mistakes.
- **Resolution & display fixes:** Added standard and ultrawide render resolutions (`800x600` through `5120x1440` plus `Auto`), fixed resolution picker hover glitches, and fixed a macOS bug where switching to high resolutions could trap the mouse cursor in a small box.
- **Cleaner in-match menus:** Removed the accidental in-match Start Tutorial trigger from Settings and streamlined the browser player top bar.
- **Performance:** Improved 3D instancing, 2D HUD batching, text caching, tactical minimap caching, and ambient weather audio mixing, plus a dedicated lightweight browser profile for smoother frame rates on phones and laptops.

### Desktop App
- **Discord integration:** Added local Discord Rich Presence, Go Live game detection, Lobby "Invite to Play" (`ants3d://`) join support, and "Watch Live" match buttons.
- **Smoother Discord sign-in:** Signing into Discord from a popup now closes cleanly instead of loading the full lobby inside the popup window.
