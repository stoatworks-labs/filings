# filings

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. **In Resolume it has been seen
> working, on the beat, but not with real music or in a show** ([Status](#status)). v0.1.1
> has only been driven through Arena's REST API on macOS: it loads in Arena 7.29, and its six
> presets are listed, recalled exactly and drawn there as stills on a test picture, never
> watched moving. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none (2 skipped). The
> measurements are by an offline harness, `fgtest`, that drives
> the real plugin class through the same `ProcessOpenGL` a host calls, in a headless GL
> context on a synthetic clock, on this Mac's GPU at two rasters. The magnets' field is the
> closed form of point poles to **1e-15**; a filing's turn under a tap matches an RK4
> integration of its torque against friction to **1e-13 rad**; a whole pass of the sheet, with
> chains, contact and the slide, matches a second, brute-force coding of the same law to
> **1e-13**. Over 40 kicks, lone filings settle within **0.4°** of where the closed form says
> they stop, and the full sheet ends **14°** from the magnets' field on average, after
> **27°** at the first kick: the lines come up over the music, not at once. Over 600 frames of
> music with no kick in it, while every magnet moves, **no filing moves by a single bit**.
> **20** deliberately wrong models and **23** one-character mutants of the shipped code are all
> caught. How hard a tap shakes the sheet, and the friction, are **chosen**, not measured: see
> [Status](#status).

Iron filings on a sheet of acetate over your clip, magnets under the sheet, and the music
tapping it, for [Resolume](https://resolume.com) Arena and Avenue: an FFGL effect, **SW
Filings**.

![A night skyline under a purple sky with a low sun, the whole frame covered in thousands of
short grey needles. Around the sun the needles point straight out from it like the spokes of a
wheel; to its right they curve over in loops towards a second centre, the textbook pattern of
a bar magnet, and far from the two centres they lie every which way](docs/hero.png)

<sub>One frame rendered by `fgtest`, not captured from Resolume: the defaults over the
harness's card, 10 s of its music in (`--kicks --frames 600`, 21 taps). The north pole is
under the sun, the south pole a third of the frame to its right.</sub>

Each filing is a tiny soft-iron needle. The magnets magnetise it along its length, so it would
turn into their field, slide up towards the poles and stick end to end with its neighbours,
but friction pins it to the sheet. **Only a tap frees it, and a tap is a kick in the music.**
Each one turns the filings part way into the field, so the field lines come up over a few
kicks; move a magnet and nothing happens until the next kick, which starts turning them
towards the new field; a quiet passage freezes everything mid-turn. Far from the magnets the
field never beats friction and the filings stay where they fell.

The clip is the light coming up through the sheet, as on an overhead projector in a physics
lesson: the filings are opaque needles in it, the clip is untouched between them, and over a
transparent part of a clip they stand on their own.

<!-- downloads:start -->

## Download

**[v0.1.1](https://github.com/stoatworks-labs/filings/releases/tag/v0.1.1)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`filings-0.1.1-macos-universal.dmg`](https://github.com/stoatworks-labs/filings/releases/download/v0.1.1/filings-0.1.1-macos-universal.dmg) | 281 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`filings-macos-universal.zip`](https://github.com/stoatworks-labs/filings/releases/latest/download/filings-macos-universal.zip) | 234 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`filings-0.1.1-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/filings/releases/download/v0.1.1/filings-0.1.1-windows-x86_64-setup.exe) | 277 KB |
| x64 · .zip archive | [`filings-windows-x86_64.zip`](https://github.com/stoatworks-labs/filings/releases/latest/download/filings-windows-x86_64.zip) | 152 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/filings/releases](https://github.com/stoatworks-labs/filings/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Video

[![Filings: iron filings that the kick taps into field lines, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=lNxMSqJHjiw)

## Controls

| Group | |
| --- | --- |
| **Magnets** | Poles (1–4), Strength (the field straight above a pole, 2–100 mT), Depth (how far under the sheet, 1–25% of the frame's height), and for each pole X, Y and Sign (N or S). |
| **Tap** | Audio (Resolume's audio input), Tap On (Onset, Beat, Half Beat, 2 Beats, Bar, Off), Tap (one tap now), Sensitivity (the onset detector), Tap Strength (0–2× the reference tap). |
| **Filings** | Friction (μ, 0.05–1), Density (how much of the sheet they cover, 5–60%), Size (a filing's length, 1/200–1/30 of the frame's height), Scatter (throw a fresh sheet). |
| **Look** | Tone (the filings' grey, from black), Mix. |

The defaults are a bar magnet, N at the left and S at the right a third of the frame apart,
40 mT, 12% of the frame's height under the sheet, tapped on every onset at the reference tap;
filings a seventieth of the frame long covering 20% of the sheet (12,478 of them), friction
0.2, drawn a dark grey (Tone 0.15). **Density and Size set the cost**: a tap's work goes as the
number of filings, up to 60,000.

Nothing but a tap moves a filing: not the magnets, not Strength, not Friction. That is the
point, and it means that without music (or Tap On a beat, or a press) the magnet controls
change nothing you can see.

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the effect's panel) has
six presets for SW Filings. Filings has no Preset control, so all six are Arena-only. Each
sets the magnets, Tap On, Sensitivity, Tap Strength, the filings and Tone:

- **Bar Magnet**: the defaults. N at the left, S at the right, tapped on every onset.
- **Like Poles**: the defaults with both poles N. The fields cancel between them and leave a
  bare seam down the middle.
- **Four-Pole Quadrupole**: four poles, N at the left and right, S at the top and bottom,
  31 mT, 7% of the frame's height deep, tapped on the beat; shorter filings (1/103 of the
  frame) covering 24% (32,730 of them).
- **Single Pole Sun**: one N pole in the middle, 38 mT, 5% deep, tapped on the bar at 1.5×
  the reference tap with friction 0.14. The filings point straight out from it like spokes.
  Short filings (1/113) covering 30% (48,541).
- **Light Filings**: the bar magnet in a light grey (Tone 0.9), fewer and longer filings
  (16%, 1/64 of the frame, 8,364 of them). For dark clips.
- **Fine Dust**: the bar magnet in the finest filings (1/182 of the frame) covering 55%, at
  the 60,000 cap, tapped every half beat at 0.8× with friction 0.12. The costliest of the six:
  a tap is about 8.5 ms of CPU at 1080p.

`presets/arena.json` has the exact names and values; the [user guide](docs/USER-GUIDE.md) says
what each control does. As with any magnet change, a preset's magnets show only from the next
tap; its filings and Tone show at once.

There's nothing to install: the first time Arena or Avenue loads Filings, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Filings/` (Avenue's own folders in Avenue)
before Resolume reads that folder. Loaded anywhere but Resolume, it writes nothing. No preset
touches Audio (your FFT routing), Mix or Arena's Opacity. Filings only replaces a preset it
wrote and you haven't changed: edit one and yours stays, delete one and it stays gone. Delete
the `SW Filings` folder to get them all back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it
writing anything. None of them flashes: the worst frame-to-frame step is 0.056 of white.

## Status

**v0.1.1.** v0.1.0 came out on 18 November 2026: measured offline on macOS, the table below;
then loaded into Resolume Arena 7.29.0 on a Mac, where it held still with tapping off and
brought the field lines up on Arena's beat; in Arena 7.27.1 on Windows the fleet's gate passed
the released DLL (9 passed, 0 failed, 2 skipped). It has not met real music in Resolume.

v0.1.1 adds the presets above, and:

- **Onset taps hold up when Resolume draws a moment more than once.** Resolume draws each
  instant two or more times at the same time, for its preview, its output and its thumbnails.
  Each extra draw used to drop the onset detector's level and the hit's peak to the floor, so
  ghost notes tapped at the default Sensitivity, soft kicks tapped as hard as loud ones, and
  extra draws could fire taps of their own and move the sheet on. Now only the first draw of
  an instant counts; the others show the same sheet. A Tap pressed during an extra draw waits
  for the next real frame. Beat taps and presses were already right.
- **Soft and partly transparent edges of keyed clips.** The composite now takes the clip's
  colour premultiplied, as Resolume hands it over, writes premultiplied colour back, and Mixes
  between the two premultiplied. Before, a half-transparent edge was weighted by its alpha
  twice. Opaque clips come out bit for bit as before.
- **Resolume's drawing state is given back as it was found**, at load, every frame and at
  unload: the program, the textures on units 0 and 1, the framebuffers, the renderbuffer, the
  pixel-upload buffer and its layout, and the blend equation. A host left in MAX blending no
  longer makes the needles vanish, and a host with a pixel-upload buffer bound no longer makes
  it draw nothing.
- **The log folder is made without a shell**, so it works when your home folder's name has a
  quote in it.
- **A fifth of the GPU memory.** The transmission buffer is one channel, not four, and the
  depth buffer nothing used is freed: 166 MB at 4K down to 33 MB. The 4K GPU time fell from
  about 1.3 ms to 0.7 ms. A tap still costs 2.5–3 ms of CPU at the defaults.

**macOS, v0.1.1 in Resolume Arena 7.29**: Resolume has only driven it through its REST API.
It loads, and every one of the six presets is listed under SW Filings and recalls exactly the
values `presets/arena.json` asks for, read back through the API. Each was drawn there as a
still on a test picture; none was watched moving, so the taps, and the fixes above, are proven
by the harness, not in Resolume. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none (2 skipped).

### Measured offline, on macOS

`tools/verify.sh` passes on this machine (Apple Silicon, macOS 26) against a fresh universal
Release build (16 November 2026 for v0.1.0; again for v0.1.1 on 5 December 2026, its oxbow
step and its "Arena presets" step included). The picture checks run at **two rasters**,
1280×720 and 320×180, and seven of them again on **Apple's software renderer** at 320×180
(six before v0.1.1); the state checks need no raster.

| check | result |
| --- | --- |
| `--field` | four poles against the closed form of point poles at 400 points, worst **1.4e-15** relative; B∥ peaks at **0.707106781 d** at **0.384900179 B0** (d/√2 and 2/(3√3)); the flux through the sheet is 2π d² B0 to **9e-15**; an N–S pair far off is the point dipole to **0.83** of the octupole's allowance |
| `--law` | 2000 random taps: the closed-form turn against RK4, worst **6.5e-14 rad**; none past its stop angle; below the friction threshold, bit for bit; Osborn's factors equal the ellipsoid's integrals to 12 digits; the torque at 10 mT **1.316348e-8 N·m**, ×4 at 20 mT |
| `--step` | one pass of 6112 filings, tapped 12 times, against the harness's own brute-force pass: worst **7.4e-14 rad** and **1.2e-14** frame heights |
| `--align` | lone filings: every angle after each of 40 taps on the closed form to **2e-13 rad**; the mean angle to the field **45°** scattered, **26.8°** after one tap, **6.5°** after 40, within **0.4°** of the asymptote. The full model: **30.8°** after one tap, **14.0°** after 40. The filings near each pole rise tap by tap (291 → 304 → 322 and 297 → 308 → 325) |
| `--dipole` | the needles' orientation read off the picture: lone filings within **1.54°** (4.68° at 320×180) of the prediction, against an instrument bias of 1.73° (4.74°) on the same patches; the full model **5.3°** (7.6°) from the dipole's direction |
| `--still` | 600 frames of music with no kick while every magnet circles and the physics controls ramp: the sheet **0 frames** different, the picture **0 frames** different. With kicks, exactly the tap frames change the sheet |
| `--taps` | taps on exactly the kick frames (and the first ghost note, before the detector's floor has built); every ghost too at Sensitivity 1; hard kicks at the reference tap to **1e-7**, soft ones at most 0.886 of it, the ghost 0.057; on the beat at 128 BPM on the right frames; a press taps once |
| `--draw` | each needle's ink is its ellipse's area to **0.09%**, centred to **0.03 px**, along its angle to **0.02°**; the clip shows through as clip × T to **0 codes**; from v0.1.1 the transmission buffer is one 32-bit float a pixel with no depth buffer, **33 MB** at 4K |
| `--alpha` | alpha = α + (1 − α)(1 − T) to **0 codes**; over a clear clip the filings reach alpha **1.0** (0.91 at 320×180, where a needle is under a pixel wide); Mix 0 the clip bit for bit. From v0.1.1, premultiplied in and out: the colour within **0.0001 codes** of the harness's premultiplied model and never above its alpha (v0.1.0's straight output was 103 codes off) |
| `--resize` | 1280×720 → 320×180 → 1920×1080 mid-run: the sheet bit for bit a run never resized; the picture **0** values from a fresh instance's |
| `--clock` | a host clock at 4.99e8 ms taps on the same frames and doses as one from 0; the unit settles offline |
| `--glstate` | a host with its own program, vertex array, buffers, renderbuffer, read framebuffer, pixel-upload buffer and layout, MAX blending, viewport, clear colour and textures on three units: InitGL, the frames (a tap, a resize, an upload buffer bound) and DeInitGL change **nothing**, and the picture drawn over it is **0** values from a clean host's. v0.1.0's frames left the program, the renderbuffer, the read framebuffer and three texture bindings changed, raised a GL error with an upload buffer bound, and drew 747,817 values differently |
| `--redraw` | from v0.1.1: every frame drawn three times at the same host time, and the clock stopped for 12 extra draws, on Onset (kicks soft and hard, a press) and on Beat: the same taps, the same sheet and **0** picture values different from one draw a frame. v0.1.0 on Onset tapped 13 times where it should have tapped 8 |
| `--diag` | from v0.1.1: the first constructor takes **0.016 ms** and makes no log folder; InitGL makes it through a path with a quote and a space in it (v0.1.0's shell command failed there) |
| `--pipe` | 2.5 frames in, exactly 2 out; bad cues and settings refused; a closed stdout (`\| head -c 1`) exits 1, not 141; from v0.1.1, 186 frames of kicks drawn three times a frame (`--repeat 3`) are byte for byte the frames drawn once |
| `--negative` | **20** deliberately wrong models, **20** caught (18 before v0.1.1) |
| mutation | **23** one-character mutants of the shipped GLSL and C++, **23** caught (21 before v0.1.1) |
| Arena presets | from v0.1.1: the preset XML compiled in is what `presets/arena.json` says |
| `tools/sweep.py` | all **25** controls measurably change the picture (with music in) |
| shaders | all 4 compile through `glslc`, not merely through Apple's driver |
| the bundle | universal (`x86_64 arm64`), exports `plugMain`, ad-hoc signs; `oxbow` reads `SW Filings` / `FG01` / `effect` and renders through it |

Render cost, from v0.1.1's verify.sh run on 5 December 2026 with other builds sharing the
machine, at the defaults (12,478 filings) with the harness's kicks: GPU time **0.06 ms** at
720p, **0.16 ms** at 1080p and **0.69 ms** at 4K (one run; v0.1.0: 0.05, 0.27 and 1.29 ms); a
whole frame without a tap **0.29**, **0.36** and **1.13 ms**. A frame with a tap adds the
tap's CPU work: **2.4**, **2.8** and **3.5 ms** median (worst **2.4**, **3.8** and **14.5 ms**,
the worst being the first tap measured). At 60,000 filings a tap frame takes **8.4 ms** at
1080p. macOS only.

### In Resolume (v0.1.0, 18 November 2026)

**macOS: Arena 7.29.0 (33052), Apple M4 Max (GL 4.1 Metal).** A local universal build of the
release source (`build-verify/Filings.bundle`, ad-hoc signed), installed for the probe and
taken out after. Arena opened a show composition, so the probe added one layer on top with a
white 1920×1080 still, put SW Filings on its clip, drove it over Arena's REST API, read Arena's
composition monitor, deleted the layer (7 layers before and after) and quit without saving.

- Arena's log: `registered extension: 'SW Filings' uid: FG01 category: 1`, beside SW
  Filament's `FI01`.
- All 31 controls shown, plus Arena's own Opacity, every default as declared. About reads
  `Filings v0.1.0 - MIT - Stoatworks Labs, stoatworks-labs.com`.
- **Tap On Off:** the composition monitor didn't change by one level in 2.5 s, nor when Pole
  1 X and Pole 2 Y moved. **Tap On Beat**, at Arena's 120 BPM: the field lines came up over
  8 seconds (a mean change of 44, then 34, levels in the middle of the frame). Off again: still.
  Bar tapped too.
- **Tap** and **Scatter** pressed over REST each worked: one tap, then a fresh sheet.
- **Onset** with the show's audio silent: no taps in 4 s. Onset on real music is untested.
- Pole Y runs up from the bottom, as the guide says: Y 0.25 put the pole in the lower quarter.
- Arena's clock is in milliseconds; the plugin's log read its scale as 0.001.

[docs/arena.jpg](docs/arena.jpg) is the composition monitor after 8 s of Tap On Beat.

**Windows: Arena 7.27.1 (15990), win-lab, no GPU (Mesa llvmpipe).** The fleet's gate
(plugin-bench `arena/expect/filings.json`) on the v0.1.0 release's own
`filings-windows-x86_64.zip`, run after the tag because win-lab was busy with other plugins'
gates until then: **9 passed, 0 failed, 2 skipped.**

- `SW Filings` registered as `FG01`, an effect. All 32 controls (Arena's Opacity and the 31)
  match name, order, type, range and default, About's version included.
- The picture has content, and **23 controls move it**, 17 of them with Tap On held at Beat:
  a magnet or friction control changes nothing until a tap.
- Arena's log clean, and Arena alive throughout.
- Skipped: Audio and Sensitivity (win-lab has no sound device). Tap and Scatter are events,
  which the gate never presses; the Mac probe pressed both.

### Not established

- **Real music, and a show.** Onset hasn't met Resolume's audio analysis on music, and where
  its FFT bins sit is unmeasured (below). Nothing was timed inside Resolume. Avenue is
  untested.
- **Windows on a GPU.** The gate ran on a software renderer. MSVC builds it in CI (first on
  7c38f44, no traps), and the release workflow loads `Filings.dll` as a host does and reads
  back `SW Filings`, `FG01`, an effect and its 31 parameters. Nothing was timed on Windows.
- **Chosen, not measured:** the friction (no checked figure for iron on paper was found), how
  long a tap frees the sheet (one reference tap turns a filing in 4 mT by tan ψ → tan ψ/e),
  the filing's shape (a 1 mm needle of aspect 5), the softened neighbour field and its reach.
- **The physics stops at first order:** filings lie flat (they never stand up over a pole),
  never saturate, and the magnets' far poles are left out.
- **Where Resolume's FFT bins sit** has not been measured; the onset detector assumes kicks are
  in the lowest quarter.
- A tap's work lands on one frame: at the defaults 2–3 ms of CPU on the kick, about 8.5 ms at
  60,000 filings (Fine Dust is there). The first tap measured at 4K has taken 14.5 to 25 ms,
  unexplained.
- **v0.1.1's fixes in Resolume.** The repeat guard, the premultiplied composite and the GL
  state are proven by the harness against what Resolume does, not watched in Resolume; there
  the presets have only been recalled and drawn as stills. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none (2 skipped).
- **Pole X runs across the frame's width**, so on a 4:3 frame the default poles sit closer in
  frame heights than on 16:9, and the pattern changes with the frame's shape.
- The defaults were chosen over five of Resolume's bundled clips through `--pipe`, looked at as
  stills, not in a show.
- No Preset control (the six presets are only in Resolume's own menu) and no OpenFX port. The [user guide](docs/USER-GUIDE.md) is the long version of
  all this, and the [browser demo](#browser-demo) is a port (below).

## Build

macOS (universal: Apple Silicon and Intel):

```bash
git clone --recursive https://github.com/stoatworks-labs/filings
```

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
```

```bash
cmake --build build
```

```bash
cmake --install build
```

The last one copies `Filings.bundle` into `~/Documents/Resolume Arena/Extra Effects`. Restart
Arena and it's under Effects as **SW Filings**.

Windows needs Visual Studio 2022 and vcpkg (for GLEW); see `.github/workflows/ci.yml`.

## Building and testing

```bash
OXBOW=/path/to/oxbow tools/verify.sh
```

That's the whole lot: shader hygiene and `glslc`, a fresh universal build with no warnings,
the bundle's architecture, plist and ad-hoc signature, a host's view of it through `oxbow`
(required), every check at two rasters and seven on the software renderer, the pipe (once a
frame and drawn three times a frame), the negative controls, the mutants, the sweep for dead
controls, the Arena presets and the render cost. `CLAUDE.md` lists the checks one by one;
`./build/fgtest --all` runs them all, and `--repeat N` draws every frame N times at one host
time, as Resolume does.

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit (stoatworks-backend/resolume-presets),
turns that into the XML under `presets/arena/`, which is committed and compiled into the
plugin, and `tools/verify.sh` checks it is current.

Render a frame of your own:

```bash
./build/fgtest --out /tmp/filings.png --kicks --set "Poles=4" --set "Strength=0.9"
```

Run a clip through it:

```bash
ffmpeg -i in.mov -f rawvideo -pix_fmt rgba - | ./build/fgtest --pipe --kicks --fps 30 --size 1280x720 | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 30 -i - out.mov
```

## Browser demo

[filings-demo.stoatworks-labs.com](https://filings-demo.stoatworks-labs.com/) runs the plugin's
own GLSL in WebGL2, unedited, drawing a sheet laid out by a JavaScript port of its CPU half (the
magnets' field, the tap and the trigger) that only a reader checks, over the harness's card or
the page's generated clips. No audio reaches it, so Tap On's default, Onset, never taps there:
press Tap, or set Tap On to a beat at the page's tempo. A tap runs on the page's one thread, so it
costs a frame or so at the defaults. It is a demo, not the plugin, and the page lists what it
leaves out.

## License

MIT. See [LICENSE](LICENSE) and [ATTRIBUTIONS.md](ATTRIBUTIONS.md).

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->
