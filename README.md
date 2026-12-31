<p align="center">
  <img src="assets/branding/github-social-preview.jpg" alt="meApps — Local-First Creative, Document &amp; Developer Suite" width="100%" />
</p>

<div align="center">
  <h1>meApps</h1>
  <p><strong>Local-first creative, document, and developer applications for web and Windows.</strong></p>
  <p>ชุดโปรแกรมสร้างสรรค์ เอกสาร และเครื่องมือพัฒนาที่ประมวลผลในเครื่อง 100% — ไม่ส่งไฟล์ขึ้นคลาวด์ ฟรี และโอเพนซอร์ส</p>
  <p>
    <a href="https://meapps.vercel.app"><img src="https://img.shields.io/badge/portal-meapps.vercel.app-6366f1?style=flat-square&labelColor=111215" alt="Web Portal" /></a>
    <a href="https://github.com/methastrategy/meApps/actions/workflows/pull-request.yml"><img src="https://github.com/methastrategy/meApps/actions/workflows/pull-request.yml/badge.svg" alt="CI" /></a>
    <a href="https://github.com/methastrategy/meApps/releases"><img src="https://img.shields.io/badge/portal_pkg-v1.0.3-a3e635?style=flat-square&labelColor=111215" alt="Portal v1.0.3" /></a>
    <a href="https://tauri.app/"><img src="https://img.shields.io/badge/desktop-Tauri_v2-ea580c?style=flat-square&labelColor=111215" alt="Tauri v2" /></a>
    <a href="SECURITY.md"><img src="https://img.shields.io/badge/privacy-100%25_local-10b981?style=flat-square&labelColor=111215" alt="100% Local" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-a1a1aa?style=flat-square&labelColor=111215" alt="MIT License" /></a>
  </p>
  <p>
    <a href="https://meapps.vercel.app"><strong>Open Web Portal</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://meapps.vercel.app/downloads/">Downloads</a>
    &nbsp;&middot;&nbsp;
    <a href="#application-suite">Application Suite</a>
    &nbsp;&middot;&nbsp;
    <a href="#documentation">Docs</a>
    &nbsp;&middot;&nbsp;
    <a href="CHANGELOG.md">Changelog</a>
  </p>
</div>

---

## Overview

**meApps** is the central portal, catalog, and Windows launcher for a suite of private-by-design applications. Every tool runs **100% locally** inside your browser sandbox or native Tauri v2 desktop shell — no accounts required for core workflows, no cloud uploads, no subscriptions, and zero telemetry.

This repository hosts the web portal (`meapps.vercel.app`), the central app catalog (`catalog/`), shared packages (`packages/`), and the Windows Launcher (`launcher/`). Individual studios live in dedicated standalone repositories and publish versioned web and desktop releases assembled by `scripts/build-web.js`.

---

## Quick Access

| App | Web App | Desktop / Source | Status |
| :--- | :--- | :--- | :--- |
| **meApps Portal & Launcher** | [meapps.vercel.app](https://meapps.vercel.app) | [Downloads](https://meapps.vercel.app/downloads/) · Launcher `v1.15.1` | `Active` |
| **meInter** *(Visual Builder & Code-First UI Editor)* | [`/meinter/`](https://meapps.vercel.app/meinter/) *(syncing `web-v2.4.1`)* | [Windows Setup (`v2.4.1`)](https://github.com/methastrategy/meInter/releases/tag/v2.4.1) · [`methastrategy/meInter`](https://github.com/methastrategy/meInter) | `Stable` |
| **meDocs** *(Sarabun & Thai Office Docs)* | [`/medocs/`](https://meapps.vercel.app/medocs/) | [`methastrategy/meDocs`](https://github.com/methastrategy/meDocs) | `Stable` |
| **mePDF Studio** *(Merge, Split, Compress, OCR)* | [`/mepdf/`](https://meapps.vercel.app/mepdf/) | [`methastrategy/mePdf`](https://github.com/methastrategy/mePdf) | `Preview` |
| **mePhoto Studio** *(Document Deskew & Filters)* | [`/mephoto/`](https://meapps.vercel.app/mephoto/) | [`methastrategy/mePhoto`](https://github.com/methastrategy/mePhoto) | `Preview` |
| **meDrop** *(Radial File Converter HUD)* | [`/medrop/`](https://meapps.vercel.app/medrop/) | [`methastrategy/meDrop`](https://github.com/methastrategy/meDrop) | `Preview` |
| **meSheet** *(Spreadsheets & `=BAHTTEXT`)* | [`/mesheet/`](https://meapps.vercel.app/mesheet/) | [`methastrategy/meSheet`](https://github.com/methastrategy/meSheet) | `Preview` |
| **meDeck** *(Thai Typography Slides)* | [`/medeck/`](https://meapps.vercel.app/medeck/) | [`methastrategy/meDeck`](https://github.com/methastrategy/meDeck) | `Preview` |
| **meIDE** *(Local AI Code Workbench)* | [`/meide/`](https://meapps.vercel.app/meide/) | [`methastrategy/meIde`](https://github.com/methastrategy/meIde) | `In Development` |

> [!NOTE]
> **Windows Downloads (คำแนะนำสำหรับผู้ใช้ Windows):** ไปที่ [หน้า Downloads](https://meapps.vercel.app/downloads/) เพื่อดาวน์โหลดตัวติดตั้งเดสก์ท็อปที่เผยแพร่จริง หากตัวติดตั้งยังไม่ได้ EV code-sign ให้ตรวจสอบค่า SHA-256 และกด **More info → Run anyway** ใน Windows SmartScreen.

---

## Architecture

```mermaid
flowchart LR
  subgraph Shared["Shared Packages"]
    Tokens["@mecraft/ui-tokens"]
    Bridge["@mecraft/core-bridge"]
    Photo["@mecraft/photo-core"]
  end

  subgraph Portal["meApps Portal & Launcher"]
    Catalog["catalog/ (registry + lockfile)"]
    Hub["meapps.vercel.app + Windows Launcher"]
  end

  subgraph Studios["Standalone Repositories"]
    Stable["Stable: meInter, meDocs"]
    Preview["Preview: mePDF, mePhoto, meDrop, meSheet, meDeck"]
    Dev["In Dev: meIDE & Media/CAD Suites"]
  end

  Shared --> Portal
  Catalog --> Hub
  Studios -->|"Pinned web-v* artifacts"| Catalog
```

---

## Application Suite

Applications are grouped by actual release readiness from [`catalog/registry.json`](catalog/registry.json) so you know immediately what is ready for daily work.

### Stable / Active

| Icon | Application | Version | Stack | Description |
| :---: | :--- | :---: | :--- | :--- |
| <img src="public/branding/mecraft-suite.png" width="32" alt="meApps" /> | **meApps Hub** | `1.15.1` | Tauri v2, Rust, Vite, TS | Central portal, catalog, window manager, and release launcher |
| <img src="public/branding/meinter.png" width="32" alt="meInter" /> | **[meInter](https://github.com/methastrategy/meInter)** | `2.4.1` | Pure TS AST, CodeMirror 6, Tailwind v4, Tauri v2 | Hybrid visual builder & code-first UI editor patching real HTML/TSX/CSS with device frames, Motion Studio, Live Audit HUD, and `@meinter/mcp` |
| <img src="public/branding/medoc.png" width="32" alt="meDocs" /> | **[meDocs](https://github.com/methastrategy/meDocs)** | `1.0.5` | marked, KaTeX, Mermaid, pdf-lib | Distraction-free document & Thai office studio with Sarabun templates and PDF/DOCX export |

### Public Preview

| Icon | Application | Version | Repository | Description |
| :---: | :--- | :---: | :--- | :--- |
| <img src="public/branding/mepdf.png" width="32" alt="mePDF" /> | **mePDF Studio** | `1.0.4` | [`methastrategy/mePdf`](https://github.com/methastrategy/mePdf) | Client-side PDF merge, split, compression, AES-256 encryption, and OCR |
| <img src="public/branding/mephoto.png" width="32" alt="mePhoto" /> | **mePhoto Studio** | `1.0.4` | [`methastrategy/mePhoto`](https://github.com/methastrategy/mePhoto) | 4-point homography document deskew, Otsu binarization, and Magic Color filters |
| <img src="public/branding/medrop.png" width="32" alt="meDrop" /> | **meDrop Radial HUD** | `1.0.0` | [`methastrategy/meDrop`](https://github.com/methastrategy/meDrop) | Zero-window radial drag-and-drop file converter HUD |
| <img src="public/branding/mesheet.png" width="32" alt="meSheet" /> | **meSheet Studio** | `1.0.0` | [`methastrategy/meSheet`](https://github.com/methastrategy/meSheet) | Client-side spreadsheet grid with formulas and `=BAHTTEXT` |
| <img src="public/branding/medeck.png" width="32" alt="meDeck" /> | **meDeck Studio** | `1.0.0` | [`methastrategy/meDeck`](https://github.com/methastrategy/meDeck) | Thai typography presentation and slide deck studio |
| <img src="public/branding/mevector.png" width="32" alt="meVector" /> | **meVector Studio** | `1.0.0` | [`methastrategy/meVector`](https://github.com/methastrategy/meVector) | Vector illustration workbench (early web preview) |
| <img src="public/branding/me3d.png" width="32" alt="me3D" /> | **me3D Studio** | `1.0.0` | [`methastrategy/me3D`](https://github.com/methastrategy/me3D) | Spatial 3D mesh and PBR lighting preview |
| <img src="public/branding/mefilm.png" width="32" alt="meFilm" /> | **meFilm Studio** | `1.0.0` | [`methastrategy/meFilm`](https://github.com/methastrategy/meFilm) | Timeline video studio preview |
| <img src="public/branding/melight.png" width="32" alt="meLight" /> | **meLight Studio** | `1.0.0` | [`methastrategy/meLight`](https://github.com/methastrategy/meLight) | Photo grading and LUT studio preview |
| <img src="public/branding/meanima.png" width="32" alt="meAnima" /> | **meAnima Studio** | `1.0.0` | *(standalone)* | Motion design and keyframe animation studio *(redirected from `/memotion`)* |
| <img src="public/branding/meaudio.png" width="32" alt="meAudio" /> | **meAudio Studio** | `1.0.0` | [`methastrategy/meAudio`](https://github.com/methastrategy/meAudio) | Browser audio waveform & editing preview |

### In Development (Early / Subject to Change)

> [!IMPORTANT]
> Tools in this section are actively evolving. APIs, file formats, and UI layouts may change significantly before reaching `Stable`.

- **meIDE (`1.3.0` local / [`/meide/`](https://meapps.vercel.app/meide/) preview)** — Local AI code editor & terminal workbench ([`methastrategy/meIde`](https://github.com/methastrategy/meIde)). Currently under active development; expect breaking UI and workflow updates.
- **Additional In-Dev Studios in Catalog:** `meCAD`, `meTexture`, `meMaterial`, `meAni`, and `meREA`.

---

## Engineering Principles

1. **Local-First Sandbox:** Document, image, and source-code processing execute strictly on the user's device. Zero background cloud uploads.
2. **Memory Discipline:** Heavy document workflows target bounded DOM/heap usage with LRU thumbnail eviction for large multi-page PDFs.
3. **Thai–Latin Typography:** Latin fonts precede Thai (`'Plus Jakarta Sans', 'Inter', 'IBM Plex Sans Thai'`), with `letter-spacing: 0` and generous line-height on Thai text to avoid diacritic clipping.
4. **Compositor-First Motion:** Prefer `transform` and `opacity` transitions with `prefers-reduced-motion` support.
5. **Accessible Touch Targets:** Interactive mobile controls maintain `>= 44 × 44 px` hit areas.
6. **Verified Artifact Assembly:** `catalog/web-artifacts.lock.json` pins exact GitHub release tags, commits, byte sizes, and SHA-256 digests verified during `build:web`.

---

## Repository Topology

| Folder / App | Responsibility | Repository |
| :--- | :--- | :--- |
| `meApps/` (`launcher/`, `catalog/`, `packages/`) | Web portal, catalog, shared packages, Windows Launcher | [`methastrategy/meApps`](https://github.com/methastrategy/meApps) |
| `meInter/` | Visual builder & code-first UI editor | [`methastrategy/meInter`](https://github.com/methastrategy/meInter) |
| `meDocs/` | Thai office & Markdown/PDF document studio | [`methastrategy/meDocs`](https://github.com/methastrategy/meDocs) |
| `mePdf/` | Local PDF engineering studio | [`methastrategy/mePdf`](https://github.com/methastrategy/mePdf) |
| `mePhoto/` | Document scanning & enhancement studio | [`methastrategy/mePhoto`](https://github.com/methastrategy/mePhoto) |
| `meDrop/` | Radial drag-and-drop converter HUD | [`methastrategy/meDrop`](https://github.com/methastrategy/meDrop) |
| `meSheet/` | Client-side spreadsheet studio | [`methastrategy/meSheet`](https://github.com/methastrategy/meSheet) |
| `meDeck/` | Presentation & slide studio | [`methastrategy/meDeck`](https://github.com/methastrategy/meDeck) |
| `meIde/` | AI code workbench *(in development)* | [`methastrategy/meIde`](https://github.com/methastrategy/meIde) |
| `meVector/`, `me3D/`, `meAudio/`, `meFilm/`, `meLight/` | Creative preview studios | [`meVector`](https://github.com/methastrategy/meVector) · [`me3D`](https://github.com/methastrategy/me3D) · [`meAudio`](https://github.com/methastrategy/meAudio) · [`meFilm`](https://github.com/methastrategy/meFilm) · [`meLight`](https://github.com/methastrategy/meLight) |

---

## Building the Portal

```sh
npm ci
npm test
npm run typecheck
npm run check:docs
npm run build:web
```

`npm run build:web` validates `catalog/registry.json`, downloads and verifies pinned release archives from `catalog/web-artifacts.lock.json` against their SHA-256 digests, and assembles the production site into `dist/`. See [docs/standalone-release.md](docs/standalone-release.md) for artifact updates.

---

## Documentation

- [Architecture Blueprint](docs/meApps-architecture.md) — Portal structure, release model, and studio register
- [Design System](docs/DESIGN_SYSTEM.md) — Darkroom tokens and Thai–Latin typography rules
- [Standalone Release Guide](docs/standalone-release.md) — Updating `web-artifacts.lock.json` and preview checks
- [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Security Policy](SECURITY.md) · [Privacy Policy](https://meapps.vercel.app/privacy/)

---

## License

Licensed under the **[MIT License](LICENSE)** — Copyright (c) 2026 Metha / methastrategy.
