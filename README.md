# Rimlight

Music-reactive ambient lighting for the Windows desktop. Rimlight reads what is playing, takes its colours from
the album cover, and lights the edges of every display in time with the music. Original code and branding,
inspired by the idea behind apps such as iBaila.

> **Status: v0.3.** v0.1 (detection, cover colours, audio analysis, edge lighting, settings, tray) has been built
> and run on Windows. v0.2 added the glass player, cover flow, synced lyrics and the cover tray icon. v0.3 adds
> the animated wallpaper and Spotify sign-in with search, library and play. The performance dashboard and global
> shortcuts are **not built yet** (see [Roadmap](#roadmap)); there are no placeholder buttons for them. See
> `CHANGELOG.md` for exactly which files changed.
>
> **Read [What has and has not been verified](#what-has-and-has-not-been-verified) before building.** The v0.3
> Rust additions (Spotify, wallpaper attach, credential store, file dialog) were written without a Rust toolchain
> or a Windows machine, so expect a possible compile error on the first `cargo check`.

## What works today

| Area | Implemented |
| --- | --- |
| Edge lighting | Transparent, click-through, always-on-top overlay window per display; WebGL glow with rounded corners; per-edge on/off; intensity, thickness, blur, corner radius, animation speed, sensitivity, saturation, brightness; album colours or up to four custom colours; per-display looks; smooth palette crossfade between songs |
| Reactivity | Bass, mid, treble, loudness, kick and percussion pulses from FFT analysis of system audio; soft passages animate slowly and dimly, drops snap; gentle breathing when no audio data exists; everything stops when playback pauses |
| Detection | Event-driven Windows media-session (GSMTC) provider: title, artist, album, cover, play state, position, duration, controls; picks the right player when several are open |
| Settings | Typed, validated, versioned; SQLite; debounced writes; restored on restart |
| Player | Floating glass card: cover-tinted background, transport, seek, pin above other windows, opacity, remembers position and size, opens from a tray click. A cover flow of what you played recently (kept on this PC), and the current lyric line |
| Lyrics | Opt-in lookups from LRCLIB (off by default), cached on this PC; synced lyrics on the desktop in the album's colours with position, size, display and timing offset; honest states for instrumental, untimed and not found |
| Wallpaper | While music plays, a window behind your desktop icons shows an animated backdrop in the cover's colours that moves with the beat, with a centre panel: the album cover, a video file you choose (looped, muted), or the song's music video from YouTube (your own API key). Freezes under maximized windows and full-screen games; removed when music pauses; your real wallpaper setting is never touched |
| Spotify | Sign in with your own Spotify app (PKCE, tokens in Windows Credential Manager). The player gets a Browse tab: search, your playlists and saved albums, one click starts the song on your Spotify player (waking the desktop app if needed) |
| Shell | Tray icon that shows the current cover with a ring in its colour; left click opens the player, right click the menu (now playing, player, edge lighting, desktop lyrics, settings, quit); single instance; optional start with Windows; windows are destroyed when closed so an idle app is only the tray |
| UI | Home (now playing, controls, seek, live spectrum), Appearance (live preview with the real renderer), Player, Lyrics, Wallpaper, Integrations (with the Spotify account), General |

## Requirements

- Windows 10 version 1809 or newer, or Windows 11
- The WebView2 runtime (ships with Windows 11 and current Windows 10)
- To build: [Rust](https://rustup.rs) 1.80+ with the **MSVC** toolchain, Visual Studio 2022 Build Tools with the
  *Desktop development with C++* workload, Node.js 20+ (22 recommended)

## Run it

```powershell
npm install
npm run tauri dev        # desktop app with hot reload
```

UI-only work needs no Rust: `npm run dev` serves the interface in a browser with a built-in mock backend (a fake
track, fake audio, two fake displays). The mock is stripped from production builds.

## Build the installer

```powershell
npm install
npm run tauri build
```

The installer lands in `src-tauri\target\release\bundle\nsis\` (`Rimlight_0.1.0_x64-setup.exe`). It installs
per user and needs **no administrator rights**.

## Tests

```powershell
npm run test:unit          # envelope, colour, merge-patch, formatting, LRC (Node's built-in test runner)
npm run check              # TypeScript type-check
cd src-tauri; cargo test   # FFT, analyzer, palette, settings, merge-patch, source classification, lyrics, tray icon
```

If `cargo check` reports errors, that is expected on a first build of code that has never met a compiler.
For the v0.2 additions the likeliest places are `lyrics.rs` (the `ureq` 2 API), `controller.rs` (window builder
methods), `tray.rs` and `history.rs`.

## What has and has not been verified

| Verified, in a sandbox | How |
| --- | --- |
| Audio analyzer algorithm (bands, auto-gain, kick/percussion onsets) | Python reference implementation run against synthetic drum, bass and pad audio: 30 of 30 kicks found at about 13 ms latency, no false beats on steady tones, sensitivity scales the result. The Rust code is a line-for-line port. |
| Palette algorithm | Same approach on synthetic covers (dominant colours, small vivid logo on a dark cover, monochrome, transparent) |
| Glow shader and renderer | Run in headless Chromium with software WebGL: compiles, renders rounded corners, per-edge toggles, additive halos; the animation loop stops completely after fade-out |
| Frontend logic | 14 unit tests pass (envelope adaptation, colour, merge-patch, formatting, demo beat, LRC parsing, line lookup, lyrics fallbacks) |
| UI | All pages, the player (cover flow, Browse), the desktop lyrics (over a deliberately bright wallpaper) and the wallpaper page (cover panel, and a real video file playing in the centre panel) rendered in headless Chromium against the mock backend and reviewed as screenshots; production bundles contain no mock code |
| Spotify and PKCE helpers | The Rust test suite includes the RFC 7636 PKCE example, percent-coding and response-mapping tests (written, not run here) |

| **Not** verified | Why |
| --- | --- |
| **Compilation of the v0.2 and v0.3 Rust additions** (history, lyrics, player, Spotify, wallpaper, credential store, file dialog) | No Rust toolchain in the authoring environment. v0.1 was compiled and run by its user. |
| **Attaching the wallpaper behind the desktop icons** on Windows 10, 11 and 11 24H2 | Needs Windows. The method follows a published implementation (tauri-plugin-widgets) and covers both desktop layouts, but this exact code has not run. |
| **Spotify sign-in and playback** against the live service, **LRCLIB** lookups, **YouTube** lookups | No network or accounts in the authoring environment |
| GSMTC detection, WASAPI loopback, click-through overlays, tray, autostart, installer | Needs Windows |
| Multi-monitor, DPI changes, sleep/resume, fullscreen suppression | Needs real hardware |
| The final fonts (Instrument Sans, Fraunces) | Installed from npm on first `npm install`; screenshots used fallbacks |
| CPU, GPU and memory figures | Nothing measured yet. Treat any number you see elsewhere as unmeasured. |

[`docs/TEST_PLAN.md`](docs/TEST_PLAN.md) lists what to check by hand on Windows 10 and 11.

## Source map

```
src/                    React + TypeScript UI (settings window)
  ipc/                  typed wire contract with the Rust core
  state/store.ts        small external store, optimistic settings patches
  overlay/              WebGL edge-light renderer (shared with the preview) + overlay window entry
  player/               floating glass player (React) and its cover flow
  lyrics/               desktop lyrics overlay (plain TypeScript)
  wallpaper/            animated wallpaper page: WebGL aurora + centre panel (plain TypeScript)
  lib/                  pure logic with unit tests (envelope, colour, merge-patch, LRC parsing)
  dev/mock.ts           browser-only mock backend (dev builds only)
src-tauri/src/
  media/                providers: trait, source classification, Windows GSMTC backend, hub
  artwork/              cover decoding, palette extraction
  audio/                loopback capture, FFT, analyzer
  overlay/              per-display overlay windows, Win32 helpers
  settings/             model, validation, merge-patch, SQLite store
  history.rs            recently played + lyrics cache (own SQLite file)
  lyrics.rs             opt-in LRCLIB lookup
  lyrics_win.rs         the desktop lyrics window
  spotify.rs            Spotify sign-in (PKCE) and Web API calls
  secrets.rs            Windows Credential Manager wrapper
  youtube.rs            opt-in music-video lookup
  wallpaper.rs          the wallpaper window manager
  wallpaper_win.rs      attaching a window behind the desktop icons (user32 calls)
  commands_ext.rs       Spotify, wallpaper and YouTube commands
  controller.rs         the one thread that decides which windows exist and when audio runs
  commands.rs, tray.rs, lib.rs, state.rs
docs/ARCHITECTURE.md    decisions, data flow, performance and privacy design
docs/TEST_PLAN.md       manual test plan for Windows 10/11
```

## Sources and what each can do

Detection uses the Windows media controls, the same sessions Windows shows in its volume flyout. That is a
legitimate, documented API; no scraping, no microphone, no sign-in.

| Source | Track, cover, state | Play/pause, skip | Seek | Search | Lyrics |
| --- | --- | --- | --- | --- | --- |
| Spotify desktop | Yes | Yes | Player-dependent | Not yet (needs Spotify's Web API and a sign-in) | Yes, via LRCLIB when allowed |
| Apple Music / iTunes for Windows | Yes | Yes | Player-dependent | Not yet (needs MusicKit and an Apple developer token) | Yes, via LRCLIB when allowed |
| Amazon Music desktop | Yes | Yes | Player-dependent | No public API | Yes, via LRCLIB when allowed |
| YouTube Music, SoundCloud (browser) | Yes, as "Web players" | Yes | Page-dependent | Not yet | Yes, via LRCLIB when allowed |
| Local players (Media Player, foobar2000, MusicBee, VLC...) | Yes, if the player publishes to Windows | Yes | Player-dependent | n/a | Yes, via LRCLIB when allowed |

"Player-dependent" is real: each player tells Windows which controls it supports, and Rimlight greys out
whatever the player does not offer rather than pretending.

App-id matching for the services above is a heuristic (see `media/provider.rs`). Unknown players still work; they
are labelled "Media player".

## Privacy and security

- The microphone is never opened. System audio is read through WASAPI *loopback* (what the PC plays), analysed
  in memory into a few numbers per frame, and discarded. Nothing is recorded, stored or sent anywhere.
- **Nothing goes online unless you switch on a feature that needs it, and each one says what it sends:**
  lyrics lookups (title, artist, album, length to lrclib.net; Lyrics page, off by default), Spotify (your own app,
  search terms and playback commands to Spotify; Integrations), and YouTube music videos (title and artist to
  Google, with your own key; Wallpaper). Answers are cached locally. Settings and history are local SQLite files in
  `%APPDATA%\com.rimlight.desktop`; logs are in `%LOCALAPPDATA%\com.rimlight.desktop\logs`.
- Sign-in tokens and the YouTube key are stored in **Windows Credential Manager**, never in the settings database
  or in logs (error messages are scrubbed of the key). Spotify sign-in uses PKCE with a loopback redirect, so no
  client secret exists anywhere.
- No administrator rights; per-user installer; no downloaded scripts are ever executed.
- Overlay windows have the minimum permission: they can listen for events and nothing else (no file, window or
  network access). The UI's content security policy forbids remote code.
- Everything crossing the UI boundary is validated and clamped in Rust (`settings/model.rs`).

## Performance design

- **Nothing runs while paused.** Pause stops audio capture immediately, fades the light, stops the render loop,
  hides the overlay windows after about two seconds, and destroys them after a configurable delay (default 45 s).
  Closing the settings window destroys it too, so an idle Rimlight is the Rust process and a tray icon.
- **Event-driven media detection.** Windows events wake a worker; no polling loop (one 10 s safety re-sync).
- **One fragment shader per display**, no CSS blur filters, no React in the overlay. Power saving halves the
  render resolution and caps frames at 30.
- **Adaptive rendering.** The loop only runs while the light is visible or fading.
- Hides during full-screen apps by default (games, full-screen video).

## Known limitations

- **Browsers share one entry.** Windows reports which browser plays, not which site, so YouTube Music and
  SoundCloud cannot be told apart from other tabs. A small browser extension is on the roadmap.
- **Loopback hears everything** the PC plays (notification sounds, calls), not just the music app. Per-process
  capture, where Windows supports it, is on the roadmap. Exclusive-mode audio apps bypass loopback; the light then
  breathes gently instead of following beats.
- **Taskbar clicks.** The taskbar can climb above the overlay for up to ~3 s after you click it; the overlay
  re-asserts itself on a timer.
- **First light is not instant.** Overlay windows are created on demand; the first playback after a long pause
  spends a fraction of a second starting WebView2.
- **Overlay memory.** Each overlay is a WebView2 renderer for as long as music plays. Not yet measured.
- **The cover flow browses history; it cannot start a song.** Windows media controls can pause, skip and seek, but
  not "play this track". Starting songs from the player needs each service's own API and sign-in.
- **The player's glass is tinted, not see-through.** The card takes the cover's colour; real desktop blur
  (acrylic) is a later step.
- **Lyrics quality is the community database's.** Timing also depends on the position your player reports; the
  sync offset on the Lyrics page compensates. The desktop lyrics window exists whenever lyrics are on and music
  plays, even for a song that has none (it then draws nothing).
- **Spotify, honestly.** Spotify's rules since February 2026 shape this feature. Every user must register their own
  Spotify app (the owner needs Premium; such apps are limited to a handful of users), so there is no shared login.
  Search returns at most 10 results per type, and Spotify no longer tells apps whether an account is Premium:
  Rimlight reacts to Spotify's own "Premium required" answer. Rimlight **starts songs on your Spotify player; it
  does not stream Spotify's audio inside its own window.** That would need Spotify's browser playback SDK, which is
  remote code that this project's rule against running downloaded scripts excludes, and it depends on DRM support in
  the embedded browser that has not been verified.
- **Apple Music, YouTube Music, SoundCloud and Amazon Music cannot be signed in to.** Apple needs a paid developer
  token, and the others have no public playback API for third-party apps. They are still *detected* when they play.
- **The wallpaper's music video** comes from YouTube's embedded player with your own API key. Many official videos
  forbid embedding, YouTube may refuse embeds from some apps, and it starts at the song's position but cannot be
  kept in sync after seeking. When it fails the cover is shown. A video file of your own always works.
- **The wallpaper window is the riskiest new piece.** It depends on how Windows lays out the desktop, which has
  changed between versions. If it cannot attach it shows an error on the Wallpaper page and removes itself.
- No macOS yet. The provider layer is cross-platform in shape; the media backend and overlay helpers are
  Windows-only today.

## Troubleshooting

| Symptom | Try |
| --- | --- |
| Nothing detected | Press play first; Windows lists a player only once it has played. Integrations > Rescan. Make sure the player and Rimlight run at the same privilege level (not one as administrator). |
| Wrong source drives the light | Integrations: turn off the source you do not want (browsers are the usual culprit). |
| Light shows but ignores the beat | Home shows "Audio analysis". If unavailable, the default output device could not be opened for loopback. Check the log; try another output device. |
| No light on one display | Appearance: select that display and check "Light this display". Is a full-screen app running? (General: "Hide during full-screen apps"). |
| Overlay steals clicks | Please report with `%LOCALAPPDATA%\com.rimlight.desktop\logs`. Click-through relies on `set_ignore_cursor_events` and has not been tested on real hardware yet. |
| Settings window is white or blank | Install or repair the WebView2 runtime. |
| Settings lost | A corrupt value is backed up to the `settings.backup` row of `rimlight.db` and defaults load. |

## Roadmap

| Phase | Content | State |
| --- | --- | --- |
| 1 | Research and architecture | Done, see `docs/ARCHITECTURE.md` |
| 2 | Foundation: Tauri 2, React, settings, tray | Written, awaiting first compile |
| 3 | Media detection, palette, lighting engine, multi-display | Written, awaiting first compile |
| 4 | Floating glass player with cover flow, synced lyrics (LRCLIB), animated wallpaper | Written (v0.2, v0.3); awaiting Windows testing of the wallpaper |
| 5 | Performance page with live CPU/RAM/GPU, global shortcuts, notifications, update checks | Planned |
| 6 | Windows 10/11 test pass, installer hardening | Planned |
| 4b | Spotify sign-in, search, library, play on your Spotify | Written (v0.3) |
| later | In-app audio playback (needs a decision on Spotify's browser SDK, see limitations), browser extension (site-aware web players), built-in local-library player, macOS | Planned |

## Screenshots

`docs/screenshots/` holds renders produced during development in headless Chromium: the edge-glow renderer with six
styles, and the settings pages, the floating player (including Browse), the desktop lyrics and the wallpaper (cover and video
panels) running against the browser mock backend. They show layout and the album-driven
colour scheme; they use fallback fonts and are not captures of the Windows app.
