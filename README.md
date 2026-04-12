# VR Gameboy Emulator
**// Currently only a rough concept, development still ongoing for exporting to standalone headsets like Quest or Pico**
**A fully functional Original Game Boy (DMG) emulator built in Unity (C#), playable inside a virtual reality environment.**

> 🎮 [Watch the Demo](https://drive.google.com/file/d/14_9mVZJsXZd3joc0SvVOPSWBpv8WyC4e)

---

## Overview

This project emulates the original Nintendo Game Boy (DMG model) — hardware released in 1989 — and places it inside an interactive VR environment built with Unity. You can pick it up, load a ROM, and play it as if you were holding the real thing, either in a VR headset or on desktop.

The emulator handles the core DMG hardware: CPU instruction execution, memory mapping, cartridge ROM loading, joypad input, and real-time LCD rendering — all running inside a Unity scene.

---

## Features

- **DMG CPU emulation** — Sharp LR35902 instruction set, registers, flags, and interrupt handling
- **Memory map** — ROM banks, VRAM, OAM, I/O registers, and HRAM implemented per DMG spec
- **ROM loading** — Load `.gb` ROM files at runtime; cartridge header parsing for MBC type detection
- **Real-time LCD rendering** — Background tiles, window layer, and sprite rendering at 60fps
- **Input mapping** — D-pad, A, B, Start, Select mapped to VR controller and keyboard inputs
- **VR environment** — Interactive scene built in Unity; the Gameboy is a physical object you hold, rotate, and interact with
- **Desktop mode** — Fully playable without a VR headset; VR is optional

---

## Tech Stack

| Layer | Technology |
|---|---|
| Engine | Unity (C#) |
| Platform | PC (VR-optional) |
| VR SDK | OpenXR / SteamVR compatible |
| Language | C# |
| Target Hardware | Original Game Boy (DMG) |

---

## How to Run

### Desktop (no VR required)
1. Clone the repository
2. Open in Unity (2022.3 LTS or later recommended)
3. Open the `MainScene` scene
4. Press Play in the Unity Editor, or build to your target platform
5. Load a `.gb` ROM file when prompted

### VR Mode
1. Connect a compatible VR headset (SteamVR or OpenXR)
2. Follow the same steps as above — the scene will automatically detect the headset
3. Use the VR controllers to interact with the Gameboy object in the scene

> **Note:** You must supply your own legally obtained `.gb` ROM files. No ROMs are included in this repository.

---

## Project Structure

```
/Assets
  /Scripts
    /CPU          — LR35902 instruction set emulation
    /Memory       — Memory map, ROM loading, MBC handling
    /GPU          — LCD renderer, tile/sprite pipeline
    /Input        — Controller and VR input mapping
    /UI           — In-scene Gameboy object, VR interaction logic
  /Scenes
    MainScene     — Primary VR environment
  /Prefabs
    GameboyShell  — The interactive 3D Gameboy object
```

---

## What I Learned

Building this required understanding hardware at a level most software projects don't demand:

- How the DMG CPU executes instructions cycle-by-cycle and how flags affect branching
- How Game Boy memory banking works for cartridges larger than 32KB
- How the PPU (pixel processing unit) draws background tiles, sprites, and the window layer in real time
- How to bridge low-level emulation logic with Unity's rendering and input systems
- How to design an interactive VR scene around a functional software object

---

## Screenshots / Demo

📹 [Full Demo Video](https://drive.google.com/file/d/14_9mVZJsXZd3joc0SvVOPSWBpv8WyC4e)

---

## Author

**Joshua Easo**
[LinkedIn](https://www.linkedin.com/in/joshua-easo-81b1a7196) · [GitHub](https://github.com/GoshDaKirby) · [Portfolio](https://GoshDaKirby.github.io/portfolio)

---

## License

This project is for educational and portfolio purposes. No copyrighted ROM files are included or distributed. Game Boy is a trademark of Nintendo Co., Ltd.
