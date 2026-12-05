# filings

Iron filings on a sheet over the clip, magnets under it, and the music tapping the sheet, for
Resolume Arena/Avenue as one FFGL effect. Point poles give a closed-form field; each filing is
a soft-iron needle that turns into it, slides up |B|² and chains with its neighbours, but
friction pins it until a tap (an onset, a beat or a press) frees it. The clip is the light
through the sheet. C++/GLSL, CMake MODULE → universal `.bundle` (macOS) + Windows `.dll`. MIT.

| id | display name | bundle | type |
| --- | --- | --- | --- |
| `FG01` | `SW Filings` | `Filings.bundle`, `com.stoatworks.ffgl.filings` | effect |

Read `AGENTS.md` before touching the tap (`Sheet::Tap`, `Sheet::Pass`, `Turn`), the field
(`FieldAt`), the onset detector and its hit (`Audio.cpp`), the trigger, the clock and the
repeat guard (`IsRepeat`), the GL state (`GLState.h`), or the composite.

Public at https://github.com/stoatworks-labs/filings, released v0.1.0 (2026-11-18); v0.1.1
next (onset taps under repeat draws, premultiplied in and out, the host's GL state put back, a
fifth of the GPU memory, six Arena presets).

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build -j8`
- Install to Resolume: `cmake --install build` (into Arena's Extra Effects).
  Never from a shared session on this Mac: the Arena probes copy a bundle in and take it out
  again (AGENTS.md says how).
- Render offline: `./build/fgtest --out /tmp/f.png` (the defaults over the harness's card,
  6 s in, no music, so no taps: add `--kicks` for the harness's music); the summary line gives
  the filings and the taps
- A clip of your own: `--clip clip.rgba` (raw RGBA at `--size`, top row first)
- List parameters: `./build/fgtest --list`
- Set anything by name: `./build/fgtest --set "Poles=4" --set "Strength=0.8"`
  (a standard control takes the host's 0..1; an option takes its name)
- Press something later: `./build/fgtest --at 100 "Tap=1"`; music in the Audio buffer: `--kicks`
- Draw every frame N times at one host time, as Resolume does: `--repeat N` (any mode; default 1)
- Film: `./build/fgtest --film 600 --size 1280x720 --kicks --script cues | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - out.mp4`
- A clip through it: `ffmpeg -i in.mov -f rawvideo -pix_fmt rgba - | ./build/fgtest --pipe --kicks --fps 30 --size WxH | ffmpeg -f rawvideo -pix_fmt rgba -s WxH -r 30 -i - out.mp4`
- Constants: `python3 tools/constants.py` prints the filing's numbers that `source/Physics.*` carries.

## Verify
- Everything: `OXBOW=/path/to/oxbow tools/verify.sh` (GLSL reserved words, `glslc`, the
  submodule pin, a fresh universal build with no warnings, lipo, plist, ad-hoc signature,
  `oxbow probe` and `selftest` (required: no oxbow is a failure); every check at 1280x720 and
  320x180; seven again on Apple's software renderer; `--offline`; `--pipe`, and 186 frames of
  kicks with `--repeat 3` byte for byte the frames drawn once; the negative controls; 23
  mutants; the sweep; the Arena presets; the bench). `KEEP_BUILD=1` reuses `build-verify/`.
- Every check at once: `./build/fgtest --all`. One at a time (`--size WxH`: that raster alone):
  - **State, no GL**: `--field` (the poles' closed form, B∥'s peak, the flux, the far
    dipole, signs), `--law` (the closed-form turn against RK4; Osborn's factors against the
    integrals; the torque and friction), `--step` (one pass of a busy sheet against the
    harness's own brute-force pass), `--align` (40 taps: not at once, the lone filings' stop
    angles, the full model under 22.5°, filings piling at each pole).
  - **Picture**: `--dipole` (the needles' orientation off the picture against the dipole,
    through a calibrated structure tensor), `--draw` (each needle's ink, centroid and axis;
    clip × T; the transmission buffer R32F with no depth buffer, 33 MB at 4K), `--alpha`
    (α + (1 − α)(1 − T); premultiplied in and out, colour never above alpha; Mix 0 bit-exact).
  - **Nothing moves without a tap**: `--still` (600 frames of hats while the magnets move: 0
    bits), `--taps` (on the kicks, the ghosts only at Sensitivity 1, hard kicks at the full
    dose, the beat, a press).
  - **The rest**: `--resize` (mid-run: the sheet bit for bit), `--clock` (a clock at 4.99e8 ms
    taps what one from 0 does; the unit settles offline), `--glstate` (a dirtied host, MAX
    blend and an unpack buffer bound included, through InitGL, frames with a tap and a resize,
    and DeInitGL: nothing changed, and the picture a clean host's bit for bit).
  - **The host's habits (v0.1.1)**: `--redraw` (each frame drawn three times, and the clock
    stopped for 12 more draws, on Onset and on Beat: the same taps, sheet and picture as one
    draw a frame; named so because `--repeat` is the option), `--diag` (the first constructor
    under 5 ms with no log folder; InitGL makes it through a path with a quote in it).
- The checks can fail: `./build/fgtest --negative` (20 wrong models), `tools/mutate.sh`
  (23 mutants, arm64, 320x180, perl alarm at 300 s; `ONLY=n` runs one).
- No dead controls: `python3 tools/sweep.py` (with the harness's music; `--bare` drops it).
- Render cost: `./build/fgtest --bench` (720p, 1080p, one 4K run).
- `FGTEST_RENDERER=software` runs any of it on Apple's software renderer (not `--still` or
  `--resize`: AGENTS.md says why). verify.sh runs dipole, taps, draw, alpha, clock, glstate
  and redraw there. Its new textures hold garbage, not zero: clear the output before comparing
  pictures outside the host's viewport.
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (kit path overridable with `ARENA_PRESETS_KIT`; skipped
  loudly without the backend checkout).
- Shared Mac: arm64 builds while iterating, no 4K loops, never kill a process you didn't start.
- Browser demo: `python3 -m http.server 8700 --bind 127.0.0.1 --directory demo`, then
  http://127.0.0.1:8700/ (`demo/vendor/` is the shared kit: never edit it). After changing a
  shader run `python3 demo/tools/check_shaders.py --write`; `verify.sh` runs it without `--write`
  and fails on any drift. `demo/port.js` is a hand port of the CPU half: change it with the C++.

## Notes
- **All the physics is on the CPU in double**, in frame heights ("su") from the frame's centre
  on a sheet 2 × 1 su; the physical scale is a 1 mm filing, Size long on the frame. The GPU only
  draws the needles the CPU has placed (an instanced quad each, multiplied into an R32F
  transmission buffer, its SDK depth buffer freed) and composites, premultiplied in and out
  (Resolume's convention; Mix between two premultiplied colours). No time and no field reach
  a shader.
- **Repeat draws:** Resolume draws each instant 2+ times at one SetTime. `IsRepeat()` at the
  top of ProcessOpenGL: a host-time step under `kRepeatSeconds` (0.0005 s) draws the same sheet
  and advances nothing (clock, audio, taps, Scatter, count; a Tap press waits), for up to
  `kMaxRepeats` (8) in a row; more is a stopped clock. And a frame of no time leaves the audio
  followers where they are (it used to release them whole), except the first frame.
- **Count taps with `State().Taps()`**, never `LastDose()`: under repeats it shows only the
  frame's last draw.
- **`ScopedGLState` (`GLState.h`)** wraps InitGL, ProcessOpenGL and DeInitGL: program, units 0
  and 1, renderbuffer, draw/read framebuffers, unpack buffer and layout, blend equation, put
  back on every return; add blending forced while drawing. A host's MAX blend made the needles
  vanish; a bound unpack buffer made it draw nothing.
- **The state is written on tap frames only.** `Sheet::Tap` is the only thing that moves a
  filing, `Scatter` the only thing that replaces them; Density and Size append or drop at the
  end of a seeded sequence.
- A tap is two Jacobi passes from a snapshot on 8 threads by filing; the result does not depend
  on the thread count. Neighbours are found in cells 1.5 L square.
- All host parameters are 0..1 and mapped in `Controls.cpp`; options hold the element index;
  Tap and Scatter act on the rising edge.
- GLSL reserved words (`patch sample input output filter common active half layout flat
  packed`, `noise1`–`noise4`) must not be identifiers; `verify.sh` greps for them.
- Override `SetTextParameter` to return `FF_SUCCESS` for the About block, or no host can
  instantiate the plugin.
- `filings_core` is an OBJECT library: the plugin registers itself from a file-scope
  constructor nothing references.
- The macOS build must be universal. Check with `lipo`, never the build log.
- `source/StoatworksAbout*.h` and `ATTRIBUTIONS.md` are generated by stoatworks-backend's
  `sync-about.py` and `sync-attributions.py`; edit them there.
- **Public:** `stoatworks-labs/filings`, checked out at `~/Projects/resolume/filings` (every
  edit there goes through a worktree). `ci.yml` runs on every push and pull request (macOS
  `fgtest --offline` and glslc, a Windows MSVC build); `release.yml` builds the universal
  bundle, the Windows DLL (checked by `tools/wincheck.ps1`), the zips, the dmg and the
  installer, and publishes on a `v*` tag. A `workflow_dispatch` run builds without
  publishing: that is how a Windows DLL gets to win-lab before a tag. CI cannot sign: the
  autosign agent on the release Mac signs and notarises the macOS assets after publication.
  GitHub Actions only because the repo is public (the fleet's rule).
- The spec is `~/Projects/resolume/specs/SPEC-filings.md`.

## Diagnostics

`source/Diag.{h,cpp}`: log file only, no crash handler (this runs inside Resolume).

    ~/Library/Logs/filings/filings.YYYY-MM-DD.log
    %LOCALAPPDATA%\filings\logs\filings.YYYY-MM-DD.log

`FILINGS_LOG_DIR` overrides the folder. The folder is made with mkdir(2), never a shell (a
quote in $HOME broke `mkdir -p`). `diag::resetForTest()` forgets it, for `--diag`. The
constructor does not open the log, but inside Arena/Avenue the preset installer's logger
(`presetLog`) calls `diag::init` itself, so the constructor can touch the disk there.

## Arena presets
- SW Filings (`presets/arena/Video Effects/SW Filings/`) has six, all Arena-only (there is no
  Preset control): Bar Magnet, Like Poles, Four-Pole Quadrupole, Single Pole Sun, Light
  Filings, Fine Dust. Ledger `FG01` (`arena_presets_embed(filings_core … FG01)`).
- **`presets/arena.json` is hand-written.** Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both: the
  build only embeds the XML. Values are the host's 0..1; choices are by option NAME, looked up
  in `presets/arena-schema.json`.
- `keep`: Audio, Mix, Opacity. Tap, Scatter and the About block are never carried.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a running
  Arena; redo it when a control changes. `check` and `shots` need Arena restarted on the new
  build.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the kit's
  `sync.sh`; edit the master. The constructor calls `installBundled`, which writes only inside
  Arena/Avenue, once per process, and never deletes: keep preset names stable once shipped.
  `STOATWORKS_ARENA_PRESETS=off` stops it.
- In Arena 7.29 on macOS, over REST only: all six listed, recalled exactly and drawn as
  stills, never watched moving. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none (2 skipped).
