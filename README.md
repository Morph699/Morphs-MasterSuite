<img width="832" height="1248" alt="image" src="https://github.com/user-attachments/assets/48efff7c-0216-4040-ac05-cce071162806" />

### Morphs MasterSuite (Web / Mobile Workstation — Public Consumer Edition)

---
Quick Start Guide

Extract the Archive: Extract all html files into a single folder on your device.

Launch the Suite: Double-click and open morphs_Mastersuite.html in your web browser.
Load the Utilities: Click the second dropdown menu and select all the required HTML tool files.

All the tools will now load into the workspace.

Activate Your License: Click Activate to purchase a license or enter your existing product key—this single activation unlocks all the tools at once. 

Why Use the Browser Edition? Running Morphs MasterSuite runs directly in your browser giving you full folder-mode access, allowing you to load and process entire directories at once. (In contrast, the standalone APK version only supports loading single files or .zip archives.)

**Morphs MasterSuite (v2.15 Public Edition)** is an air-gapped, zero-telemetry mobile workstation hub engineered to consolidate 21 dedicated native utilities and creation studios into a single, high-performance command center. Designed specifically for modern mobile browsers, MasterSuite operates as an in-memory operating shell that eliminates app bloat, storage clutter, and background resource drain.

By running entirely on top of a **client-side IndexedDB storage vault**, MasterSuite allows users to import single-file `.html` utility releases directly into device storage. Once imported, each tool launches instantly into an isolated RAM sandbox (`iframe.srcdoc`) with zero network roundtrips, zero external dependencies, and complete hardware feature delegation.

---

### Key Architectural Pillars

* **Public Distribution Hardening:** Distraction-free suite focused strictly on end-user utilities, multimedia creation, and device diagnostics.
* **In-Memory Vault & Sandbox Execution:** Powered by IndexedDB (`MorphsMasterSuiteDB`, store: `installed_tools`). Stored utilities execute in an isolated RAM sandbox with delegated access to device sensors, cameras, microphones, and Web Audio DSP nodes.
* **Smart Auto-Launch & Zero Blue-Screen Architecture:** Intelligently boots into the previously used utility or the first available installed tool. If the vault is empty, it displays a crisp, high-contrast setup cover card to eliminate blank or blue viewports on first boot.
* **Android SAF Picker Bypass:** Employs an unrestricted file picker declaring `accept="*/*"` that bypasses Android 13/14+ Google Photo Picker hangs and Storage Access Framework (SAF) directory stalls.
* **11-Theme Accessibility Vault & Dynamic Mixer:** Features 10 pre-calibrated WCAG AAA accessibility palettes (including Soft Slate, Dark Stealth, Nordic Frost, Dracula, Matrix Green, and Cyber Yellow) plus **Slot #11 — The Morphs Dynamic Theme Mixer**, enabling real-time RGB palette blending with automatic $4.5:1$ text contrast guards.
* **Hardware Notch Shield (52px):** A dedicated hardware-safe buffer that adds a top 52px hazard-striped zone (`body.deadzone-active`), ensuring camera punch-holes and curved displays never obscure workspace controls or tool headers.
* **Morphs Fullscreen Engine v2.10:** Edge-to-edge viewport immersion featuring floating exit pills, vendor-prefixed Fullscreen API bridging, and hardware Android back-button (`popstate`) interception.
* **Pure-RAM Bare-Metal Reset:** Performs a complete in-memory factory reset—purging volatile arrays, IndexedDB databases, and localStorage cache without triggering prohibited page reloads.

---

### Complete 21-Tool Public Catalog

1. **Morphs Android Doctor (📱)**  
   *Hardware Diagnostics & Stress Lab*  
   3-room hardware diagnostic bench featuring 8 quick checks, 13 expanded laboratory audits (touch digitizer matrices, ghost touch traps, multi-touch sentries, dB acoustic studio, camera hardware), and forensic WebGL thermal and 3D GPU stress tests.

2. **Morphs Asset Forge & Icon Master (🔮)**  
   *Graphics & Vector Synthesis*  
   Euclidean 3D chroma knockout engine with feathering controls, 7-frame multi-resolution `.ico` binary compiler (16px to 256px), SVG compound vector path tracer, and local asset storage.

3. **Morphs CalcPad (🧮)**  
   *Scientific Surface & Stealth Note Vault*  
   Dual-surface scientific calculator with multi-item calculation tape, coupled with a PIN-activated, zero-knowledge encrypted stealth vault (PBKDF2-SHA256 with 310,000 rounds + AES-256-GCM) for private markdown notes and live checklists.

4. **Morphs Chronos (⏱️)**  
   *Tactical Time & Habit Engine*  
   Air-gapped interval management suite featuring oversized touch targets, tactical SVG progress rings, 84-day habit streak matrices, Web Audio procedural alarms (with shake-to-wake / math challenge dismissals), and sub-millisecond lap timers.

5. **Morphs CodePad (📝)**  
   *Developer Assembler & Scratchpad*  
   Multi-block code assembler and continuous script merger designed for multi-part LLM code recombination, developer scratchpad workflows, and zero-lag text manipulation.

6. **Morphs DataVault (🛡️)**  
   *Air-Gapped Credential Safe*  
   Client-side encrypted credential and identity vault utilizing PBKDF2-SHA256 (310,000 rounds) and AES-256-GCM encryption in a standardized `MVAULT-V1` JSON envelope, featuring auto-lock inactivity sentries and procedural QR code rendering.

7. **Morphs DupeSweep (🧹)**  
   *Perceptual Image Deduplicator*  
   Privacy-first image deduplication engine powered by perceptual 64-bit dHash algorithms, low-resolution filtering, smart auto-keep logic, split-volume Zero-RAM ZIP repacking, and Termux local bridge streaming.

8. **Morphs EXIF-Zero (🧼)**  
   *Forensic Metadata Stripper*  
   Zero-dependency client-side metadata purging and forensic sanitization workstation. Strips EXIF/IPTC/XMP chunks, converts formats (JPEG/WebP/PNG), applies Target-KB compression squish, and visualizes privacy risk radar scores.

9. **Morphs FieldKit (📐)**  
   *Precision Workshop Instruments*  
   Air-gapped tactile instrument containing a 2-axis spirit level with zero-calibration tare, high-contrast tactical screen light, edge-flush top-down caliper with bank-card calibration, hardened camera LED torch, and trade fraction converters.

10. **Morphs FileRenamer (🏷️)**  
    *Batch File Renaming Studio*  
    Device-local batch file renaming engine supporting 12 procedural rule types (regex replacement, prefixes/suffixes, numbering, case conversion, date stamps), folder flattening, live diff previews, and direct Zero-RAM ZIP re-exports.

11. **Morphs FocusFlow Studio (🎧)**  
    *Procedural Audio & Productivity HUD*  
    Productivity environment driven by 8 mathematical procedural audio DSP synthesizers (alpha binaural, brownian noise, rainfall, thunderstorm, cosmic drone, crickets, fan, stream), a 4-stage Pomodoro stepper, and vector 7-segment clock HUDs.

12. **Morphs Glitch & ASCII Lab (👾)**  
    *Visual Glitch & Text Mangler*  
    Retro image processing and typography distortion laboratory featuring RGB channel shift, VHS tracking tears, CRT scanlines, pixel sorting, 8-dot Unicode Braille converters, 11 Unicode font styles, and a 3-band Zalgo text engine.

13. **Morphs Image Gen (🎨)**  
    *Neural Diffusion Studio*  
    Neural diffusion workspace with custom API key bypass architecture, 16×16 rate-limit interceptors, subject-guided Image-to-Image transformations, corner watermark inpainting, and an integrated Meme Studio.

14. **Morphs Item Identifier (🔍)**  
    *Visual AI Recognition Studio*  
    Camera-driven visual recognition suite featuring 1.0x–8.0x hardware digital zoom, low-bandwidth network payload optimization, Pantone 5-swatch palette analysis, and an IMDb entertainment metadata bridge.

15. **Morphs MixForge Studio (🎛️)**  
    *Dual-Deck Mobile DJ Console*  
    Offline mobile DJ console featuring twin scratch-sensitive turntables, an 8-pad responsive soundboard, 8 procedural ambient beds with automated bass ducking, and real-time MP3 mixdown recording.

16. **Morphs Motion Studio (🌊)**  
    *4D Parallax & Depth Compositor*  
    Kinetic 5-plane 4D parallax depth stage operating on 1000px CSS perspective. Features dual-plane subject separation, device gyroscope sway, 32 floating atmospheric particles, and 10s looping video export.

17. **Morphs NetPulse (🌐)**  
    *Network & Telemetry Radar*  
    Air-gapped network diagnostics suite offering an always-unlocked 4-second live heartbeat monitor, 0–1000 Mbps bandwidth gauge, radio signal strips, 32-port scanner, WebRTC STUN privacy leak detection, and CIDR subnet calculators.

18. **Morphs PhotoSort (🗂️)**  
    *High-Performance Photo Triage*  
    Air-gapped photo organization workstation with non-blocking IndexedDB session caching, BlazeFace/COCO-SSD local machine-vision people filtering, bottom-sheet category pickers, and Zero-RAM ZIP packing.

19. **Morphs Signal Matrix (📡)**  
    *EMF & Ultrasonic Spectrogram*  
    Hardware sensor instrument combining a tri-axis EMF magnetometer (0–160 µT gauge with audio Geiger feedback), an ultrasonic 1024-bin acoustic FFT radar for detecting high-frequency coil whine, and an AR camera viewfinder visualizer.

20. **Morphs SteganoShield (🛡️)**  
    *Carrier Steganography Armor*  
    Military-grade image carrier steganography utilizing an STG1 37-byte RGB LSB envelope, PBKDF2/AES-256 payload encryption, Mulberry32 PRNG pixel shuffling, anti-steganalysis dithering, and difference heatmaps.

21. **Morphs VidSquish (🗜️)**  
    *Offline Video Compressor & Transcoder*  
    Device-local video processing studio designed to shrink oversized clips to target file sizes (optimizing for WhatsApp, Discord, and email attachments) or transcode footage into animated GIFs and full-resolution uncompressed stills—operating 100% offline in client-side RAM.

---

### Technical Specification Matrix

| Metric / Dimension | Specification Standard |
| :--- | :--- |
| **Delivery Target** | `MasterSuite_updated.html` (Single Contiguous HTML Document) |
| **Mobile Runtime Target** | Single-File HTML5 / PWA / Android WebView (Web2APK, Hermit, AppCreator24) |
| **Active Tool Count** | Exactly 21 Applications |
| **Storage Architecture** | IndexedDB (`MorphsMasterSuiteDB`, store: `installed_tools`) |
| **Execution Sandboxing** | RAM Isolated `iframe.srcdoc` with Full Hardware Feature Delegation |
| **Comment Standards** | Strict AppCreator24 `//`-Only Syntax (Zero `/* ... */` comment tokens in `<script>`) |
| **Palette Engine** | 10 Token-Mapped WCAG Presets + Slot #11 Morphs Dynamic Theme Mixer |
| **Hardware Buffer** | 52px Notch Safe-Zone Buffer (`body.deadzone-active`) |
| **Privacy Baseline** | Zero analytics, zero external network calls, dynamic ASCII byte-array contact obfuscation |
