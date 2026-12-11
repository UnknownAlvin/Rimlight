Rimlight

Music-reactive ambient edge lighting, spatial frosted-glass album player, animated desktop wallpaper, and live synced lyrics for Windows 10 & 11.

Rimlight listens to whatever is playing on your PC—Spotify, Apple Music, YouTube Music, web browsers, or local media players—and surrounds your screen with a living, beat-reactive ambient glow, translucent 3D album cover flow, synced desktop lyrics, and a music-reactive wallpaper behind your desktop icons.

Features

1. Spatial Frosted-Glass Album Player

3D Cover Flow Carousel: Smooth, drag- and scroll-enabled 3D album deck with frosted-glass bezels, dynamic album-art color extraction, and inline track metadata.

Perspective "Continue Playing" Queue: A 3D-tilted smoked-glass stack on the left showing your current track (with live equalizer bars and accent tint) and recently played songs.

Floating Glass Transport Dock: Compact translucent control bar with playback transport (Previous, Play/Pause, Next), scrubbing progress bar, pagination dots, inline Spotify search, and one-click toggles for mini lyrics, wallpaper, edge lighting, and settings.

Frameless & Always-on-Top: Floats cleanly over your desktop wallpaper without opaque window borders and can be pinned above other windows.

2. Music-Reactive Edge Lighting

Real-Time Audio & Palette Analysis: Captures system loopback audio via WASAPI and samples dominant colors from the active track's album artwork.

Perimeter Rim Shader: Renders a smooth, hardware-accelerated WebGL perimeter glow with subtle twinkling starlight nodes that pulse with bass and percussion.

Multi-Monitor Support: Configure edge glow across your primary display or all connected monitors without blocking mouse clicks (WS_EX_TRANSPARENT).

3. Live Desktop Lyrics

Frame-Accurate LRC Sync: Automatically fetches timed lyrics and synchronizes line transitions to your media player's live playback position (0 ms default bias plus user-adjustable offset).

Click-Through Overlay: Renders floating gradient lyrics directly on your desktop with smooth upward transitions and automatic fade-out when paused.

4. Animated Desktop Wallpaper

Behind-Icons Desktop Layer: Attaches behind your Windows desktop icons without modifying your actual Windows wallpaper setting—closing or pausing Rimlight restores your original desktop immediately.

Three Centerpiece Modes:

Album Cover: Centered glass card over a beat-reactive WebGL aurora and blurred artwork backdrop.

Music Video: Automatically embeds the track's official music video via YouTube inside the centered 16:9 glass card (requires a free YouTube Data API v3 key in Wallpaper settings).

Local Video: Loop any .mp4 or .webm video file behind your desktop icons.

Quick Start (Pre-Built Release)

Extract Rimlight-final.zip anywhere on your PC (for example, C:\Users\<You>\Apps\Rimlight).

Double-click rimlight.exe to launch.

Control Rimlight from the Windows System Tray:

Left-click the tray icon to show or hide the floating spatial album player.

Right-click the tray icon to open Settings, toggle Edge Lighting, Desktop Lyrics, or Wallpaper, or Quit.

System Requirements

OS: Windows 10 (version 1809 or newer) or Windows 11 (x64)

Runtime: Microsoft Edge WebView2 Runtime (pre-installed on Windows 11 and updated Windows 10)

No administrator privileges or external runtime installers required.

Building from Source (Windows)

Prerequisites

Node.js 20+ (22 LTS recommended)

Rust 1.80+ (x86_64-pc-windows-msvc toolchain)

Visual Studio 2022 Build Tools with the Desktop development with C++ workload

One-Click Build & Package

From the rimlight/ directory, run:

BUILD_AND_PACKAGE.bat


Or run the steps manually in PowerShell:

# 1. Install frontend dependencies
npm install

# 2. Run TypeScript checks and unit tests
npm run check
npm run test:unit

# 3. Run Rust unit tests
cd src-tauri
cargo test
cd ..

# 4. Build the standalone Windows executable
npm run tauri build -- --no-bundle


The compiled executable is output to src-tauri\target\release\rimlight.exe.

Configuration & Data Locations

Settings & Playback History: %APPDATA%\com.rimlight.desktop\

Application Logs: %LOCALAPPDATA%\com.rimlight.desktop\logs\

Optional Integrations

YouTube Music Videos: Open Settings → Wallpaper, select Music video under In the middle, and paste a free YouTube Data API v3 key (stored securely in Windows Credential Manager).

Spotify Search & Library: Open Settings → Integrations to connect your Spotify Client ID for inline catalog search and playback control.

Project Structure

rimlight/
├── src/                    # React + TypeScript + WebGL frontend
│   ├── lyrics/             # Click-through desktop lyrics overlay
│   ├── overlay/            # WebGL perimeter edge-lighting shaders & renderer
│   ├── pages/              # Settings UI (Home, Appearance, Player, Lyrics, Wallpaper, Integrations)
│   ├── player/             # Spatial 3D Cover Flow & frosted-glass transport dock
│   └── wallpaper/          # Desktop wallpaper WebGL aurora & media card
├── src-tauri/              # Rust + Tauri v2 Windows backend
│   └── src/
│       ├── artwork/        # Album art decoding & color palette extraction
│       ├── audio/          # WASAPI loopback FFT & beat envelope analyzer
│       ├── media/          # Windows GSMTC session & timeline listener
│       ├── overlay/        # Topmost click-through overlay window manager
│       └── youtube.rs      # YouTube Data API search & loopback iframe host
├── BUILD_AND_PACKAGE.bat   # Automated Windows build & ZIP packaging launcher
└── package-rimlight.ps1    # Verification, staging, and archive creation script
