<h1 align="center">LagSlice</h1>

<p align="center">
  <b>Free, open-source adaptive RTMP relay &amp; live stream optimizer for Windows (Rust + Tauri v2).</b><br>
  Built for Meld Studio &amp; MasterStream streamers — stabilizes RTMP ingest, scans optimal servers, and monitors stream health in real time.
</p>

<p align="center">
  <a href="https://github.com/thaarfknight-star/LagSlice/releases/latest"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#development">Development</a> ·
  <a href="CHANGELOG_FA.md">Changelog</a>
</p>

<p align="center">
  <a href="https://github.com/thaarfknight-star/LagSlice/actions/workflows/build-rust.yml"><img src="https://github.com/thaarfknight-star/LagSlice/actions/workflows/build-rust.yml/badge.svg" alt="Build"></a>
  <a href="https://github.com/thaarfknight-star/LagSlice/releases/latest"><img src="https://img.shields.io/github/v/release/thaarfknight-star/LagSlice?color=2DD4BF&label=release" alt="Latest release"></a>
  <a href="https://github.com/thaarfknight-star/LagSlice/releases"><img src="https://img.shields.io/github/downloads/thaarfknight-star/LagSlice/total?color=1D9E75" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3C3489" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/Tauri%20v2-Rust-534AB7" alt="Tauri v2 + Rust">
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-6A62C9" alt="MIT OR Apache-2.0"></a>
</p>

<p align="center">
  <b>English</b> ·
  <a href="docs/readme/README.fa.md">فارسی</a>
</p>

<table>
  <tr>
    <td width="33%" valign="top">
      <b>Adaptive RTMP Relay</b><br>
      High-performance Rust local RTMP relay buffering and forwarding your stream cleanly to MasterStream and ingest servers.
    </td>
    <td width="33%" valign="top">
      <b>Ingest Server Scanner</b><br>
      Tests latency and reachability across ingest endpoints so you always pick the cleanest route before going live.
    </td>
    <td width="33%" valign="top">
      <b>Live Telemetry &amp; Persian RTL UI</b><br>
      Clean multi-theme Persian RTL interface with real-time bitrate/stability monitoring and automatic updates.
    </td>
  </tr>
</table>

## Install

Download the latest Windows installer from [Releases](https://github.com/thaarfknight-star/LagSlice/releases/latest) and run it (elevated permissions supported for reliable network telemetry).

## Features

- **Focused Adaptive RTMP Relay (`relay.rs`)**: Lightweight, relay-first Rust rewrite (replacing the legacy PyQt6 version) for minimal CPU overhead while streaming.
- **Server Latency Scanner (`scanner.rs`)**: Quickly benchmarks RTMP ingest servers to find the lowest-jitter route.
- **Live Stream Health Monitor (`monitor.rs`)**: Tracks throughput, buffer health, and connection stability in real time.
- **Multi-Theme UI & Auto-Updater (`updater.rs`)**: Three curated dark themes with automatic release update checks.

## Architecture

| Module | Responsibility |
| --- | --- |
| `src-tauri/src/relay.rs` | Local adaptive RTMP ingest & upstream forwarding relay |
| `src-tauri/src/scanner.rs` | Ingest server ping & availability scanner |
| `src-tauri/src/monitor.rs` | Real-time upload & relay health telemetry |
| `src-tauri/src/updater.rs` | Signed release update checker |
| `src/` | Persian RTL dashboard UI (`index.html`, `main.js`, `styles.css`) |

## Development

```bash
git clone https://github.com/thaarfknight-star/LagSlice.git
cd LagSlice
npm install
npm run tauri dev
```

## Privacy & Security

LagSlice relays only the RTMP stream you explicitly configure and collects zero usage analytics or personal data.

## Contributors

<table>
  <tr>
    <td align="center" width="200">
      <a href="https://github.com/thaarfknight-star">
        <img src="https://github.com/thaarfknight-star.png?size=96" width="72" height="72" alt="thaarfknight-star"><br>
        <b>thaarfknight-star</b>
      </a><br>
      <sub>Creator &amp; Maintainer</sub>
    </td>
    <td align="center" width="200">
      <a href="https://github.com/apps/gemini-code-assist">
        <img src="https://www.gstatic.com/lamda/images/gemini_sparkle_v002_d4735304ff6292a690345.svg" width="72" height="72" alt="Gemini"><br>
        <b>Gemini</b>
      </a><br>
      <sub>AI Co-Developer</sub>
    </td>
  </tr>
</table>

## License

Dual-licensed under **MIT** ([LICENSE-MIT](LICENSE-MIT)) or **Apache-2.0** ([LICENSE-APACHE](LICENSE-APACHE)), at your option.

<p align="center">
  <a href="https://github.com/thaarfknight-star/LagSlice/stargazers"><img src="docs/media/star-history.svg" alt="LagSlice Star History" width="680"></a>
</p>
