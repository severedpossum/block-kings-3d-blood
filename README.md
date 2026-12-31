# BLOCK KINGS 3D (Powered by Blood WASM)

A mobile-first 3D WebGL street-fighting game powered by a real compiled **Blood (`v0.0.28`)** WebAssembly combat, physics, and AI engine.

## Play
Open `index.html` directly in any mobile or desktop browser (or enable **GitHub Pages** on `main` to play from `https://severedpossum.github.io/block-kings-3d-blood/`).

## Controls
- **Mobile Touch:**
  - **Left Thumbstick:** Move & aim in 3D
  - **PUNCH:** 3-hit boxing combo (Jab → Cross → Uppercut)
  - **KICK:** Heavy spinning sweep
  - **BLOCK / PARRY:** Hold to guard, or tap right before impact for a **Perfect Parry** stun
  - **DODGE:** Invincible roll
  - **FURY:** 360° tornado blast at 100% Hype
- **Desktop Keyboard:** `WASD` / Arrows to move, `J` Punch, `K` Kick, `L` / `Shift` Block/Parry, `Space` Dodge, `U` Fury

## Blood Engine (`main.blood`)
The entire 60 Hz simulation (hitboxes, 3-hit combos, perfect parry windows, knockback physics, wave spawning, and enemy AI) is written in [Blood](https://blood-lang.org/) and compiled to a **23.7 KB** zero-GC WebAssembly module (`hood_engine.wasm`) embedded in `index.html`.

### Rebuild the Blood WASM Module
```sh
blood check
blood test
blood build hood_engine --target wasm32-unknown-unknown --emit cdylib -o hood_engine.wasm
```
