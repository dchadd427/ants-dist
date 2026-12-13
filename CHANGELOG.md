# Changelog

Player-facing updates for **Ants & Uncles**.

## v0.27.4 - 2026-12-12

### Highlights
- **All Active Lobbies Visible:** Every active public and private lobby (including full, starting, and rematch-reserved rooms) now appears in the lobby list, while private room codes and non-host player names stay hidden.
- **Direct Desktop Updates:** Desktop app updates and download links now point directly to [`dchadd427/ants` Releases](https://github.com/dchadd427/ants/releases/latest). This is the final bridge release on `dchadd427/ants-dist` so existing installations transition seamlessly.

### Fixes
- Cleared stale `WAITING` and `PLAYING` player presence statuses across the desktop hub, web lobby, and native client when leaving a lobby, finishing a solo match, or failing to join a room.
- Disabled **Join** and skipped **Quick Join** on full, private, starting, or rematch-reserved lobby cards.

## v0.27.3 - 2026-12-11

### Visuals & UI
- **Full-Quality Web Ground:** Web `High` and `Ultra` graphics now render live PC-quality procedural ground with 3D bump normals, while `Medium` adds sharp micro-grain and bump lighting over fast pre-baked chunks.
- **Chat Attachment Button:** Swapped the lobby chat attachment button icon to a `+` symbol.

### Fixes
- Fixed ants entering or exiting the anthill leaving their shadow stuck partway through the animation.
- Fixed the in-game Settings menu sizing on macOS Retina displays so it keeps comfortable breathing room instead of filling the entire window.
- Fixed the Frame Rate Limit setting resetting on the next match or spectate in the desktop app.

## v0.27.2 - 2026-12-10

### Fixes
- Desktop installers now bundle freshly regenerated 3D ant model packs with team-tinted mandibles, antennae, and legs.
- Fixed WebGL2 shadow pop-in while panning on mobile and eliminated temporary ghost shadows left behind by ants carrying food.
- Fixed the replay activity sparkline overflowing the top of the dock bar in horizontal landscape mode.
- Made lobby chat placeholder text adapt cleanly to narrow mobile portrait screens without clipping.
- Preserved continuous 3D zoom level across display aspect and resize transitions.

## v0.27.1 - 2026-12-10

### Gameplay & Desktop UI
- **Match History custom filters:** Filter matches by **All**, **Real Players**, or **Bots Only**, search by player name or map, and filter or sort by Mode, Format, and Sort order (`Newest`, `Oldest`, `Highest Score`, `Most KOs`, `Longest`, `Most Watched`).
- **Inline Restart & Update in Settings:** Checking for updates inside **Settings → Client Updates** now shows an inline **Restart & Update** (or **Download Update**) button right in the card once ready.

### Fixes
- **Settings → Profile & Updates** now shows your signed-in profile name instead of a `Guest NNNNNN` placeholder when signed in with Discord.

## v0.27.0 - 2026-12-10

### Gameplay, Visuals & Desktop
- **Host-shared ambience & custom team colors in replays:** The lobby host now picks match ambience for all players, and both custom colony colors and match ambience are saved inside `.antsrep` replays and live spectate.
- **WebGL2 performance upgrade:** Added dynamic resolution scaling with single-pass AMD FSR 1 upscaling, smoother panning, and CPU + GPU timing readout.
- **Mobile & desktop chat improvements:** Mobile virtual keyboards no longer hide the chat composer, chat inputs auto-grow for multi-line messages, `/bots` replies display cleanly, and the mobile **Games** tab shows an active games badge.
- **Desktop client & security upgrades:** Upgraded Electron to v45, added external-link host confirmation dialogs in the desktop app, strengthened desktop sign-in warnings, and restored **Legal · Privacy · Terms** links across the lobby, welcome card, and settings.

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
