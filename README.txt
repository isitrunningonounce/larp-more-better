larp-more-better v0.6.2
Source commit a712fff
Windows x64 runtime for Xbox Series (GDK) titles
================================================

Use your own legally obtained title directory containing MicrosoftGame.config,
the title executable and its data archives.

Download
--------

Download larp-more-better-v0.6.2-universal.zip and extract it into a new
folder:
https://git.gtahub.st/larp-more-better/larp-more-better/releases/download/v0.6.2/larp-more-better-v0.6.2-universal.zip

Release page:
https://git.gtahub.st/larp-more-better/larp-more-better/releases/tag/v0.6.2

Upgrading from v0.6.0 or v0.6.1
-------------------------------

v0.6.2 keeps the cache-v06 folder, but the native shader compiler changed,
so the first launch recompiles shaders into it once. That takes about a
minute. Extract v0.6.2 into a fresh folder and copy data\, game-dir.txt,
options.ini, bindings.ini and env.ini from the old install. This package
bundles the v0.5.3 shader pack in bin\shader-replace\ (291 files) and turns
it on with shader_replace = on in options.ini. An old options.ini without a
shader_replace line now keeps the pack too, because the setting defaults to
auto. If your old options.ini says shader_replace = off, change it to on or
auto to use the pack. Set it to off to use native translation only.

Upgrading from v0.5.x
---------------------

Extract v0.6.2 into a fresh folder. Copy data\, game-dir.txt, options.ini,
bindings.ini and env.ini from the old install. Leave cache-w5-experimental\
behind. If you copy options.ini from an older install and it says
shader_replace = off, change it to on or auto to use the bundled pack.
The first launch fills cache-v06\ using four packfiles: shaders.data,
shaders.index, blobs.data and blobs.index. Later starts reuse them.

What's new in v0.6.2
--------------------

- The controller menu chord is off by default. Start and Select now reach
  the game at once, with no wait. To open the menu from a controller again,
  turn on Controller Menu Chord in F10 > Controls. Start+Select then opens
  it, with a short wait on each press. F10 always opens it.
- Native shader compiler fixes. The four tiled shadow classifier programs
  now add up only live lanes and read packed tile flags as 32-bit values.
  Compute groups that run as a single wave on NVIDIA now wait at the merge
  point after shared-memory writes, so later reads see those writes. Where
  the bundled pack has its own hand-fixed version of a program, that version
  is still used while the pack is on. The first launch rebuilds cache-v06
  once, which takes about a minute.
- The shader pack stays on after an upgrade. shader_replace now defaults to
  auto in both Desktop Launcher and launcher.cmd. With no shader_replace line
  in options.ini, the bundled pack in bin\shader-replace\ loads whenever that
  folder holds .dxil files. on and off work as before, and an explicit
  LARP_SHADER_REPLACE in env.ini still wins.
- LARP_TILED_SHADOWS=stripped in env.ini strips the 12 tiled shadow programs.
  The bundled pack replaces one of them, and the pack's version still wins
  while the pack is on. Without the switch, hosts other than native Windows
  NVIDIA (for example NVIDIA under Wine or Proton) take the same tiled shadow
  path as v0.6.0 again. v0.6.1 had moved them to the stripped forms.

What's new in v0.6.1
--------------------

- F10 Quick Side Panel and HUD draw again when frames go through a dedicated
  present queue and on 10-bit (HDR10) displays. Menu navigation wraps from the
  last row to the first and back.
- The performance HUD defaults to Compact in the top-left corner. It shows the
  presented FPS including generated frames, the frame generator actually
  running (DLSS, XeSS, Skodar or FSR), 1% LOW and CPU frame time in ms. F9
  cycles the HUD. Shift+F9 shows the classic detailed counter.
- Tree tessellation is off by default. tree_tessellation_enabled = default
  now means off, so trees stay untessellated unless you set it to on. The
  PS5 Pro and High End PC presets and the Desktop Launcher's built-in presets
  set tree_tessellation_enabled = off. Tessellated trees could flicker and add
  heavy GPU load. Turn it back on in F10 if you want it. The change applies
  after a restart.
- LARP_TILED_SHADOWS=stripped in env.ini now strips the tiled shadow programs
  as intended.
- The v0.5.3 shader pack in bin\shader-replace\ (291 files) is included
  and on by default (shader_replace = on). The shader cache stays cache-v06,
  so v0.6.0 users keep their compiled shaders.

Up-to-Date NVIDIA Drivers Required
----------------------------------
If you use an NVIDIA GPU, install up-to-date NVIDIA drivers before running
this build. Outdated drivers can cause crashes, DLSS / Frame Generation errors
or visual artifacts.

Driver and Memory Checks
------------------------
Driver & XMP/EXPO checks default to on in the Windows launcher's Diagnostics
options. Disable via `system_checks = off` in options.ini.

Quick Start
-----------
1. Open larp-launcher.exe, select your title folder, choose a hardware profile
   and click Play. PS5 Pro uses the monitor's native resolution (including
   5120x2160 ultrawide, #124), uncapped FPS and Balanced DLSS Ray
   Reconstruction. You can also use launcher.cmd.
2. On NVIDIA GPUs, apply the shader heap profile once (nv-profile --mb 2048
   or --mb 1024). This is also available in the launcher.
3. Press F10 for the live-only Quick Side Panel or Shift+F10 for the Classic
   Menu. Press Ctrl+F12 in-game to write a privacy-scrubbed local bug repro
   bundle (screenshot, position, latest save + companion saves, configs and
   logs). Keyboard, mouse and controller work together in Auto. Button icons
   follow the last device used (#66). USB DualSense plays Pad-group sounds on
   the controller speaker (#132).

Memory mode (Performance tab)
-----------------------------
- `Auto` (`low_memory = off`, default): full shader prewarm. 8 GB and 10 GB
  GPUs allow up to 4,000 MiB of streaming memory (preserving Series S's full
  3,977 MiB native pool) with the WDDM spill guard active across 7 to 17 GiB
  cards. On systems with 32 GiB of detected RAM or less, the launcher disables
  retention of blocking graphics pipelines and keeps the drawn-pipeline policy.
  At 16 GiB or less, it sets `MIMALLOC_PURGE_DELAY=10`.
- `Low RAM` (`low_memory = on`): saves extra RAM (~0.5-1 GB) for 16 GB PCs by
  trimming prewarm and streaming caches. This may add slight pop-in or load
  hitches. It sets `LARP_PREWARM_TIER=essential`, `LARP_KEEP_DRAWN_PIPELINES=1`,
  `LARP_KEEP_LASTING_PIPELINES=0`, `LARP_SHED_DXIL=1`,
  `LARP_INFLATE_CACHE_MB=0`, `LARP_TEX_UPLOAD_BOUND_MB=64`,
  `LARP_COPY_SLABS_MB=64`, `LARP_WC_KEEP=16` and `MIMALLOC_PURGE_DELAY=10`.
- Applies at the next start. Quality presets never change it and the old
  `memory_saver` key is still read without taking effect. A value for any of
  these variables in the shell or `env.ini` wins. An empty `env.ini` value
  leaves it to the engine. The launch window prints the active mode and values.

DLSS Multi Frame Generation
---------------------------
With mfg_unlocker = auto, the launcher looks for winmm.dll or MFGUnlocker.dll
in bin\mfg and mfg, then in the larp mfg or mfg-unlocker folders
under LocalAppData. A bin\winmm.dll proxy beside larp.exe is the last candidate.
An explicit LARP_MFG_UNLOCKER_DLL selects a single file in place of the search.
Empty folders and fallback candidates alone do not trigger a conflict.
The launcher warns when a selected DLL at another path competes with
bin\winmm.dll, which another DLL can load early. Keep one proxy path.
Use mfg_unlocker = off for a bin\winmm.dll proxy that belongs to another mod.

On RTX 40 (Ada), the built-in 3x to 6x unlock works out of the box (#101).
With mfg_unlocker = auto, the launcher sets LARP_MFG_UNLOCKER=1 at 3x to 6x.
larp.exe also turns on its built-in unlocker when the variable is unset so a
switch from 2x to 3x or 4x in F10 needs no restart and no extra file.
mfg_unlocker = off turns it off. On RTX 50, auto does not load an unlocker DLL
found on disk because Blackwell runs up to 6x natively.

For an external MFG Unlocker, install Streamline from Setup, choose DLSS as
the frame generator and choose 3x or 4x on the Game tab. Restart to load the
unlocker. On RTX 20/30, only an automatic generator can fall back to MVFG at
3x through 6x in the absence of an unlocker. An explicit DLSS choice stays
selected even if the runtime cannot produce the requested multiplier.

Notes
-----
- The launcher selects bin\larp-znver5.exe on AMD Zen 5 and bin\larp.exe
  on other supported x86-64-v3 CPUs. Override with `LARP_CPU_VARIANT` in
  `env.ini`.
- Optional plugins (`.dll` / `.asi`) can be placed in `mods\` or `bin\mods\`.
- Optional external MFG Unlocker DLLs are searched in `bin\mfg\`, `mfg\` and
  `%LOCALAPPDATA%\larp\{mfg,mfg-unlocker}\`.
- Shader cache is stored in `%LOCALAPPDATA%\larp-epoch3-frontier\cache-v06\`
  (shared across installs) or in this install's own `cache-v06\` when that
  folder cannot be written or a pack is still moving out of it.
- Experimental ray tracing is opt-in and off by default (including recommended
  top-end PC settings) so interior mirrors do not over-brighten.
- Native HDR is opt-in via the Display tab (`hdr = on`). Auto-updates are
  disabled. Custom switches can be added as `LARP_KEY=VALUE` in `env.ini`.

Integrity and credits
---------------------
BUILD.txt identifies the build. SHA256SUMS.txt lists the packaged file hashes.
See LICENSE and THIRD-PARTY.txt for licensing and credits.

Corresponding source
https://git.gtahub.st/larp-more-better/larp-more-better/releases/download/v0.6.2/larp-more-better-v0.6.2-source-a712fff.zip
