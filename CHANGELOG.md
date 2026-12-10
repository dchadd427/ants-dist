# Changelog

Player-facing updates for **Ants & Uncles**.

## v0.25.0 - 2026-12-09

### Gameplay & UI
- **Neutral pre-placed map bombs:** Maps can now feature pre-placed neutral bombs ready to shake up the battlefield.
- **3v1 teams:** Added support for asymmetric 3v1 team setups in lobbies and matches.
- **Hold `Tab` scoreboard:** Hold `Tab` during a match to view the live scoreboard at a glance.
- **Lobby & guest polish:** Refined hover feedback and guest player handling in lobbies.

### 3D Rendering & Performance
- **WebGL2 sharpness & performance:** Improved 3D rendering crispness and smoother frame pacing.

### Mobile & Desktop
- **Mobile chat & controls:** Added long-press chat actions, an 879-emoji picker, and voice-to-text input on mobile.
- **Windows native launch:** Fixed Windows native launches so the game opens cleanly without a background console window.
## v0.24.5 - 2026-12-09

### 3D Rendering & Visuals
- **Faster 3D terrain:** Accelerated 3D terrain rendering in WebGL2 and native OpenGL using a GPU color lookup table, pre-baked per-chunk land albedo textures, and WebGL2 fill-rate optimizations.
- **World-space weather:** Anchored rain and lightning weather effects cleanly to world space.

### Gameplay, Tutorial & UI
- **Basic Tutorial Lesson 9 (Teammate Pings):** Learn quick ping and radial tactical callouts alongside an AI ally.
- **Unified navigation & mobile top bar:** Unified the top navigation bar across Play, Matches, and Replays pages with deep links into Settings and Profile, plus a compact 54px mobile portrait top bar with a slide-down hamburger menu drawer.
- **Cleaner resolution picker:** Simplified the Video resolution picker to clean aspect-matched height tiers (Auto (Native) plus 720p, 900p, 1080p, 1440p, and 4K) with reliable web settings persistence.
- **Numerical lobby pool:** Replaced themed lobby names with a clean 25-room pool (Lobby #1 through Lobby #25) with live sidebar ping telemetry and synchronized lobby team colors across desktop and web clients.
- **Windows shortcuts:** Added direct Ants Desktop and Start Menu shortcuts in the Windows installer.

### Fixes
- Fixed intro music bleeding into active matches, replay scrub and embedded iframe audio overlap, and Web Settings Controls clipping with a clean single-column keybind layout and Reset zoom label.
- Fixed web replay and mapmaker map path resolution, popup audio handoff, and Leave Game confirmation handling in browser matches.
- Fixed Electron desktop Discord avatars (eliminating sidebar flicker and stale failed-image retries) and bundled 3D model packs cleanly without compressed duplicates.
- Fixed unsigned macOS auto-updater fallback (offering a direct Download Update action) and resolved Name-Sheet and Guest-Welcome modal clipping.

## v0.24.4 â€” 2026-12-09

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
