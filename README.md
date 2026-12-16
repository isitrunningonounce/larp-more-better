# larp-more-better v0.6.1

General-purpose Windows x64 compatibility and translation runtime for Xbox Series (GDK) titles.

[Download for Windows x64](https://git.gtahub.st/larp-more-better/larp-more-better/releases/download/v0.6.1/larp-more-better-v0.6.1-universal.zip) | [Release notes](https://git.gtahub.st/larp-more-better/larp-more-better/releases/tag/v0.6.1) | [GPL-3.0 corresponding source](https://git.gtahub.st/larp-more-better/larp-more-better/releases/download/v0.6.1/larp-more-better-v0.6.1-source-1ba3715.zip)

> **No proprietary title files or copyrighted game assets are included.** You must supply your own legally owned Xbox Series (GDK) title directory.

## Upgrading from v0.6.0

**v0.6.1 keeps the v0.6.0 shader cache.** It uses the same `cache-v06`, so upgrading from v0.6.0 needs no full shader cache rebuild. Extract v0.6.1 into a fresh folder and copy your `data\` saves, `game-dir.txt`, `options.ini`, `bindings.ini` and `env.ini` from the v0.6.0 install. This package bundles the v0.5.3 shader pack in `bin\shader-replace\` (291 files) and turns it on with `shader_replace = on` in `options.ini`. If your old `options.ini` has no `shader_replace` line, add `shader_replace = on`. Set it to `off` to use native translation only.

## Upgrading from v0.5.x

**v0.6.x uses a new shader cache.** Extract it into a fresh folder and copy your `data\` saves, `game-dir.txt`, `options.ini`, `bindings.ini` and `env.ini` from the old install. Skip `cache-w5-experimental\`. Its shader files are incompatible. If you copy `options.ini` from an older install, keep or add the line `shader_replace = on`. The first launch builds `cache-v06` in `%LOCALAPPDATA%\larp-epoch3-frontier\cache-v06\` or in the install folder under `<install>\cache-v06\`. The parallel precompiler saves shader data to four packfiles named `shaders.data`, `shaders.index`, `blobs.data` and `blobs.index`. After checking your saves and settings, you can use **Help & Tools** in Desktop Launcher to remove the old shader cache.

## What's new in v0.6.1

- **F10 Quick Side Panel and HUD.** The F10 panel and the in-game HUD draw again when frames go through a dedicated present queue and on 10-bit (HDR10) displays. Menu navigation wraps from the last row to the first and back.
- **Performance HUD.** The HUD now defaults to **Compact** in the top-left corner. It shows the presented FPS including generated frames, the frame generator actually running (DLSS, XeSS, Skodar or FSR), 1% LOW and CPU frame time in ms. Press **F9** to cycle the HUD and **Shift+F9** for the classic detailed counter.
- **Tree tessellation off by default.** `tree_tessellation_enabled = default` now means off, so trees stay untessellated unless you set it to `on`. The PS5 Pro and High End PC presets and the Desktop Launcher's built-in presets set `tree_tessellation_enabled = off`. Tessellated trees could flicker and add heavy GPU load. Turn it back on in F10 if you want it. The change applies after a restart.
- **Tiled shadows switch.** `LARP_TILED_SHADOWS=stripped` in `env.ini` now strips the tiled shadow programs as intended.
- **Bundled shader pack.** The v0.5.3 shader pack in `bin\shader-replace\` (291 files) is included and on by default with `shader_replace = on`. The shader cache stays `cache-v06`, so v0.6.0 users keep their compiled shaders.

## First install

Extract into a new folder and open `larp-launcher.exe`. Select your legally owned Xbox Series (GDK) title directory (containing `MicrosoftGame.config` or the title executable). Choose **PS5 Pro** (or another hardware profile) and click **Play**. PS5 Pro starts at your monitor's native resolution with uncapped FPS and DLSS Ray Reconstruction on Balanced. Press **F10** for the live-only Quick Side Panel or **Shift+F10** for the Classic Menu. Press **Ctrl+F12** in-game to save a privacy-scrubbed local bug repro bundle. **Performance > Memory mode** offers **Auto** and **Low RAM**. You can also configure and launch with `launcher.cmd`.

## What's new in v0.6.0

- **Native shader translation and memory.** Every shader can translate natively. This package also loads the bundled shader pack by default. Four precompile workers can each run four compiler threads. Shaders use a compact cache pack and lower memory overhead, saving roughly 1.2 GB of VRAM in testing. 8 GB and 10 GB GPUs move from a 2,880 MiB streaming cap up to 4,000 MiB (keeping Series S at its full 3,977 MiB native pool) with the WDDM spill guard active across 7 to 17 GiB cards to prevent late textures and shadow dropouts. Low-memory tuning adjusts automatically on supported systems.
- **Mirrors and portal reflections.** Fixed black planar and interior mirrors by restoring shader constant bindings across split lighting passes and guarding missing reflection inputs (#22). Experimental ray tracing stays strictly opt-in and off by default even in recommended top-end PC settings so interior mirrors do not over-brighten.
- **Intel hybrid CPUs and pacing.** Switched Intel hybrid CPUs to free core placement (`LARP_CORES=free`) by default to improve frame pacing and keep vertex skinning clean. Set `LARP_CORES=tiers` to opt into three-tier placement. Particle and visibility shader fixes also resolve stretched geometry artifacts (#67, #88).
- **Graphics and stability.** Runtime now rides out WDDM driver paging stalls with bounded watchdog heartbeats and immediate spill trims. It logs readable corrupted-archive errors on resource fixup misses and safely returns empty instead of trapping on title pool exhaustion. Late-paging textures recover by retrying bindless descriptor publication and invalidating staged SRVs. DLAA texture mip-bias is capped no sharper than Quality to prevent dirty/shimmering textures at ultrawide and native resolutions (#46). DLSS Frame Generation receives accurate HDR10 color metadata. Ray Reconstruction uses separate configuration state from Super Resolution with improved hit-distance inputs. Fixed submerged-volume and terrain column flicker (#90) and missing directional sun shadows in four-way lighting (#125). Bounded texture paging waits under heavy VRAM pressure (#120, #128) and deferred WDDM spill trimming to fix a mip-drain deadlock (#128, #130). Whole-refresh VSync pacing supports 30 FPS at 60 Hz (#133). Fixed half-resolution UI draws (#122) and 16-bit typed shader buffer reads (#100).
- **Desktop Launcher and ultrawide.** Added native `5120x2160` ultrawide support across Desktop Launcher, F10, settings, HUD staging and cutscene letterbox removal (#124). Hover feedback is immediate, settings include plain-language descriptions and **Niche Options** is searchable. The PS5 Pro setting previously labeled **Ray tracing Off** now reads **RT denoiser tuning** with **Default (stock)** selected. Monitor-native and uncapped preset defaults remain editable in F10 (#45, #124). Built-in RTX 40 unlock enables 3x to 6x DLSS Multi Frame Generation by default (#101). MFG Unlocker detects `bin\winmm.dll` and preserves selected 3x through 6x modes. XeSS Frame Generation controls appear when the required Intel libraries are installed (#127). Multi-adapter systems query Streamline on the high-performance GPU with kernel HAGS detection (#112). A Windows Developer Mode notice surfaces when frame generation is enabled.
- **Input, bug bundles and compatibility.** Press **Ctrl+F12** in-game to write a local privacy-scrubbed bug repro bundle (screenshot, location, latest committed save with companion saves, configs and logs). Mixed input defaults to on. Button icons follow keyboard, Xbox or PlayStation input live (#66). PlayStation controllers keep slots and resume after reconnects (#83). USB DualSense plays Pad-group sounds through its speaker (#132). Vehicle actions bound to the handbrake key work at the wheel (#114). TrueKeys detection has a bounded startup window (#117), F10 reliably disables mouse and keyboard passthrough (#86) and digital-only gamepads support partial trigger pressure (#79). Added vehicle pedal binding aliases (#77), fixed input profile fallback (#95) and improved save discovery and one-pass import from legacy external installations (#113). The plugin loader skips macOS `._*` sidecar files.

## Graphics and launcher settings

- **NVIDIA drivers.** Use a current driver. Older versions can cause crashes, DLSS or Frame Generation errors and visual artifacts.
- **Reflex 2 Frame Warp** is experimental and off by default. To test it on supported hardware, choose DLSS Frame Generation at 3x or 4x, enable Reflex 2 Frame Warp on the NVIDIA tab and restart. It can cause stutters, visual artifacts or crashes.
- **DLSS 5** is experimental and can cause visual artifacts, stutters or crashes.
- **Experimental ray tracing** is opt-in and off by default (including in recommended top-end PC settings) because it can over-brighten some interior mirrors.

Preset shortcuts apply their preset on first launch, when you switch presets or when the preset file changes. Repeat launches with the same preset preserve your F10 edits.

The launcher selects `bin\larp-znver5.exe` on AMD Zen 5 and `bin\larp.exe` on other supported x86-64-v3 CPUs. To select a binary manually, set `LARP_CPU_VARIANT = znver5` or `LARP_CPU_VARIANT = x86-64-v3` in `env.ini`.

## Integrity and credits

[BUILD.txt](BUILD.txt) records the build details. [SHA256SUMS.txt](SHA256SUMS.txt) lists the packaged file hashes. The engine source is GPL-3.0-or-later. See [LICENSE](LICENSE), [LICENSE.txt](LICENSE.txt), [THIRD-PARTY.md](THIRD-PARTY.md), [THIRD-PARTY.txt](THIRD-PARTY.txt) and [THIRD-PARTY-launcher.txt](THIRD-PARTY-launcher.txt) for licenses and credits.
