# intensifier

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. v0.1.0 was loaded into Resolume
> Arena on macOS and on Windows and ran there over still pictures; v0.1.1 has been loaded into
> Arena 7.29 on macOS, where its six presets were listed, recalled exactly and drawn as stills
> through Arena's REST API, never watched moving. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none (see
> [Status](#status)). Everything else below
> is established by an offline harness, `ittest`, that drives
> the real plugin class through the same `ProcessOpenGL` a host calls, in a headless GL
> context on a synthetic clock, on this Mac's GPU at two rasters and on Apple's software
> renderer. Read out of the plugin's own count buffer, the photoelectron counts are **Poisson
> in the photon rate** from λ = 4.4e-5 to 5000 a pixel a frame (every mean within **1.8σ** of
> the harness's own photon chain, every chi-square p ≥ 0.059). Read off the picture, the halo's
> rim sits at **twice the gap** to within **1.9 px** at gaps from 100 to 500 µm, and the
> automatic brightness control holds the screen's mean within **0.13%** of its limit before
> and after a **100×** step in the light, at 30, 60 and 120 fps. **28** deliberately wrong
> models and **40** one-character mutants of the shipped code are all caught. The objective,
> the brightness limit, its response time, the current limit and the honeycomb's depth are
> **chosen**, not measured: see [Status](#status).

A night-vision image intensifier tube looking at your clip, for
[Resolume](https://resolume.com) Arena and Avenue: an FFGL effect, **SW Intensifier**.

The clip is the scene, lit by starlight or moonlight. **The tube counts**: light at its
photocathode becomes a sparse stream of photoelectrons, each multiplied by the microchannel
plate by a gain that is different every time, and each burst lights a spot of green (P43) or
white (P45) phosphor. Nothing else is drawn. At starlight the picture is a shimmer of
discrete sparks that thickens into an image as the light comes up; a few events are several
times brighter than the rest (the fireflies on a dark field); round a lamp a halo forms,
brightest at its rim, its size set by the gap between the photocathode and the plate. When
a torch comes into frame the whole picture dims, because the power supply holds the screen's
mean brightness; in a very bright scene the photocathode is gated off for part of each frame
and the grain comes back. At high light a faint honeycomb, the fibre optics' multifibres,
shows through.

**Photosensitivity.** The tube turns a dark clip up, so a dark clip that pulses pulses
bright: measured with the WCAG general-flash rule (more than three flashes a second over the
whole frame or any third-of-frame window), **4** of Resolume's 33 demo clips cross the line
through it at the defaults where the bare clips did not, and **10** at 10 lux. Scintillation
on its own never does (none at 0.001 lux). A big step up in Light Level flares the whole
picture once before the tube pulls it back, so stepping it up and down three or more times a
second flashes. The [user guide](docs/USER-GUIDE.md#flashing) has the numbers.

<!-- downloads:start -->

## Download

**[v0.1.0](https://github.com/stoatworks-labs/intensifier/releases/tag/v0.1.0)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`intensifier-0.1.0-macos-universal.dmg`](https://github.com/stoatworks-labs/intensifier/releases/download/v0.1.0/intensifier-0.1.0-macos-universal.dmg) | 227 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`intensifier-macos-universal.zip`](https://github.com/stoatworks-labs/intensifier/releases/latest/download/intensifier-macos-universal.zip) | 187 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`intensifier-0.1.0-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/intensifier/releases/download/v0.1.0/intensifier-0.1.0-windows-x86_64-setup.exe) | 250 KB |
| x64 · .zip archive | [`intensifier-windows-x86_64.zip`](https://github.com/stoatworks-labs/intensifier/releases/latest/download/intensifier-windows-x86_64.zip) | 120 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/intensifier/releases](https://github.com/stoatworks-labs/intensifier/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Video

> **Photosensitivity warning:** this effect turns dark clips up, so a clip that pulses can
> flash brightly through it. Large-area flashes in the video are kept to three a second or
> fewer.

[![Intensifier: night vision that counts photons, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=n6-1X9scw5g)

## Controls

| Group | |
| --- | --- |
| **Scene** | Light Level (the scene's illuminance, 0.00001–100 lux: 0.0001 overcast starlight, 0.002 a clear moonless sky, 0.05–0.3 full moon, 3.4 the end of civil twilight). |
| **Tube** | Photocathode (Gen 2 multialkali, Gen 3 GaAs), Gain (the tube's luminous gain, 1,000–100,000 fL/fc), Phosphor (P43 green, P45 white), Gap (photocathode to plate, 50–500 µm: the halo's radius is twice it), Fixed Pattern (the honeycomb, 0–1). |
| **Look** | Mix. |

The defaults are 0.1 lux, a Gen 3 tube at a gain of 40,000 with a P43 screen, a 175 µm gap and
Fixed Pattern 0.75. **Both the light and the honeycomb were set from Resolume's own demo
clips**: 0.1 lux is where the median clip (of all 33) brings the brightness control in, so a
typical clip sits at the point where the screen is at full brightness and the scintillation
is plain; at 0.75 the honeycomb equals one frame's photon noise at 100× that light, and is a
sixth of it at the default.

**Gain only matters below that point.** Above it the brightness control holds the screen's
mean, so Gain cancels out of the picture (at 10 lux on the harness's card, Gain 0.2 against 0.8 changes one 8-bit
code in one pixel). Below it, Gain is the screen's brightness. That is how the tube works.

Over a transparent part of a clip the screen still glows (the tube's own dark emission
sparkles faintly everywhere); a transparent pixel sends the tube no light. The output is
opaque at Mix 1. From v0.1.1 the plugin takes the colour Resolume hands an effect as
premultiplied: a half-transparent pixel sends the tube its own colour's light times its
alpha, once.

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the effect's panel) has
six presets for SW Intensifier. The plugin has no Preset control, so all six are Arena-only.
Each sets Light Level, Photocathode, Gain, Phosphor, Gap and Fixed Pattern:

- **Overcast Starlight**: 0.0001 lux on a Gen 2 tube at full gain (100,000), the default gap
  and honeycomb. Sparse, crawling sparks.
- **Moonless Sky**: 0.002 lux, Gen 3 at the default gain (40,000). A picture just forming
  out of the grain.
- **Quarter Moon**: 0.03 lux, otherwise the defaults. Recognisable and plainly grainy.
- **Old Gen 2 Tube**: the default light (0.1 lux) on Gen 2 at half the gain (20,000) with a
  300 µm gap: grainier, with wider halos.
- **White Phosphor**: 0.1 lux, Gen 3 at 60,000, the P45 white screen, a tight 100 µm gap and
  a fainter honeycomb (0.5).
- **Wide Halo Honeycomb**: 0.1 lux, Gen 3 at full gain, the widest gap (500 µm) and the
  strongest honeycomb (1).

`presets/arena.json` has the exact names and values; [Controls](#controls) and the
[user guide](docs/USER-GUIDE.md) say what each one does. None of the six adds a flash of its
own: they are fixed settings with Light Level at or below the default, the scintillation is
a fresh draw for every pixel every frame (steady over any area), and the brightness control
responds at the same 0.2 s in all of them. Recalling one is a single step in light, which can
flare the picture once, as moving Light Level does.

There's nothing to install: the first time Arena or Avenue loads SW Intensifier, it writes
them into `Documents/Resolume Arena/Presets/Video Effects/SW Intensifier/` (Avenue's own
folders in Avenue) before Resolume reads that folder. Loaded anywhere but Resolume, it writes
nothing. No preset touches Mix or Arena's Opacity. The plugin only replaces a preset it wrote
and you haven't changed: edit one and yours stays, delete one and it stays gone. Delete the
`SW Intensifier` folder to get them all back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it
writing anything.

## Status

**v0.1.1, and early days.** v0.1.0 came out on 18 November 2026. The macOS build is
Developer ID-signed and notarised. There's a [user guide](docs/USER-GUIDE.md) and a
[browser demo](#browser-demo), but no OpenFX port and no Preset control (the six presets
above are in Resolume's own menu only). v0.1.1 adds the presets, and:

- **Resolume drawing a moment twice no longer runs the tube faster.** Resolume draws each
  instant two or more times at one time (preview, output, thumbnails), and each draw used to
  count a new frame of photoelectrons and step the phosphor and the brightness control: drawn
  three times, the brightness control's log gain ended up 2.19 away from drawing once. A
  repeat now shows the last frame again; past 8 in a row it's taken as a stopped clock and
  the tube runs on, as a live tube does.
- **Soft edges of keyed clips are no longer too dark.** v0.1.0 took the colour Resolume
  hands an effect as straight alpha and weighted it by alpha again, so a half-transparent
  mid-grey edge sent the tube about a quarter of the light it should (76% short). Fully
  transparent and fully opaque pixels were already right.
- **It gives Resolume's drawing state back as it found it**, from InitGL, every frame and
  DeInitGL. Under a host with its own state set (a pixel-upload buffer bound among it),
  v0.1.0 left 8 of 41 items changed and drew an empty picture.
- **The log works whatever your home folder is called.** The log folder was made by a shell
  command, which an apostrophe in the path broke; it's now made directly.
- **Less GPU memory**: 191 MiB at 2160p, from 506 MiB. Buffers that held one channel's
  worth of data were four channels wide, a depth buffer nothing used came with every pass,
  and the phosphor kept a third store it didn't need.

**macOS, v0.1.1 in Resolume Arena 7.29**: Resolume has only driven it through its REST API.
It loads, and every one of the six presets is listed under SW Intensifier and recalls exactly
the values `presets/arena.json` asks for, read back through the API. Each was drawn there as a
still on a test picture; none was watched moving, so the fixes above are proven by the
harness, not in Resolume. **v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.**

### In Resolume (v0.1.0)

![Three glowing rings in a triangle, green and yellow-green on black, each wrapped in a wide
soft green halo, as Resolume Arena's own composition snapshot shows them](docs/arena.jpg)

<sub>SW Intensifier inside Resolume Arena 7.29.0 on an Apple M4 Max, from Arena's
composition snapshot over REST, 18 November 2026: a still of Resolume's demo clip Trinity_09
at 10 lux (Light Level 0.857) with Gap at 500 µm, the rest at the defaults. The halos are the
photoelectrons that bounced back off the plate.</sub>

- **Windows: Arena 7.27.1 on win-lab, software rendering (Mesa llvmpipe, no GPU)**, the
  release's own x64 DLL, through the fleet's Arena gate on 18 November 2026, shortly after
  the tag: **9 passed, 0 failed, 0 skipped**. Arena loaded it and registered `SW Intensifier`
  `IT01` as an effect; all 12 parameters (with Arena's Opacity) matched name, order, type,
  range and default; the frame had content, 48 levels from the bare input at the defaults
  against a 0.54-level noise floor; and every control moved the picture, Gain, Gap and Fixed
  Pattern each at the Light Level where it acts (Light Level 54.7 levels, Mix 48.1, Phosphor
  38.7, Gain 19.2, Gap 5.9, Photocathode 2.9, Fixed Pattern 2.3). No shader or error lines in
  Arena's log, and Arena stayed up. The plugin's own log: llvmpipe (Mesa 26.2), `initialised`,
  and Arena's clock in milliseconds, detected (scale 0.001).
- **macOS: Arena 7.29.0 on an Apple M4 Max**, a local universal build of this source (ad-hoc
  signed, not the notarised download), mounted on a clip over Arena's REST API and read off
  Arena's composition snapshot (the middle three fifths of a 1920×1080 JPEG), over a still of
  Trinity_09:
  - all **12** parameters shown (with Arena's own Opacity) at the declared defaults, and the
    About line `Intensifier v0.1.0 - MIT - Stoatworks Labs, stoatworks-labs.com`. Its log:
    the M4 Max, `initialised`, and Arena's clock arriving in milliseconds, which it detected
    (scale 0.001);
  - two snapshots a second apart at the defaults differ by **4.9** levels a pixel: the tube
    redraws every frame. Mix 0 gives the bare still exactly (**0.0**);
  - P45 takes the green ratio G / ((R + B) / 2) from **1.82** to **1.04**: white;
  - Light Level 0 (0.00001 lux) drops the mean from **34.6** levels to **0.75** (sparks);
    Light Level 1 (100 lux) leaves it at **34.9**: the brightness control holding;
  - a step from 0.001 to 10 lux: the first snapshot after it had a mean of **69.9**, the one
    2 s later **34.9**. That is the flare, and the tube pulling it back;
  - at 0.001 lux, Gain 0 → 1 took the mean from **0.5** to **10.2**: Gain acts below the
    limit;
  - at 0.001 lux, Gen 2 against Gen 3: as bright to within 10% in linear light, and
    grainier (the picture's deviation from a 9-pixel blur **11.6** levels against **7.8**);
  - Gap 500 µm wraps each ring in a wide halo (above), 50 µm in a tight one;
  - over a white still at 10 and 100 lux, a spectral line at the honeycomb's row spacing
    (23 px in 1080) is **0.45** levels deep at Fixed Pattern 1 and **0.006** at 0: there,
    and faint, as meant;
  - Arena was quit without saving.

Not measured in Resolume: its cost, a moving clip, whether Arena hands an effect straight or
premultiplied colour (v0.1.0 assumed straight; v0.1.1 assumes premultiplied, and neither was
checked in Arena with an alpha clip), and any GPU but the M4 Max and llvmpipe.

### Measured offline, on macOS

`tools/verify.sh` passes on this machine (Apple Silicon, macOS 26) against a fresh universal
Release build of v0.1.1 (5 December 2026), its oxbow step and its "Arena presets" step
included. Every picture check runs at **two rasters**, 1280×720 and 320×180, and again on
**Apple's software renderer** at 320×180. Most numbers below are from `ittest --all` on
v0.1.0's commit (16 November 2026, an arm64 build); the rows marked v0.1.1 are from the v0.1.1
run. Statistical checks reject at p < 1e-6, about 5σ.

| check | result |
| --- | --- |
| `--poisson` | flat fields at λ = 0.02 (0.31 at 320×180, the dark emission's floor there), 0.5, 3, 9.5, 10.5, 40, 400 and 5000, and the gated dark emission's **4.4e-5** and **7e-4**, read from the plugin's count buffer: every mean within **1.81σ** of the harness's own λ (from the light, the sensitivity, the optics, the pixel's area, the frame and e), every variance within **2.1σ** of its standard error, every chi-square on the pmf p ≥ **0.059** |
| `--sampler` | on the test card, halo and all, 120,000 counts against the plugin's own λ up to 2e5: a randomised PIT uniform, p **0.80** (0.057 at 320×180) |
| `--charge` | the plate's charge for N photoelectrons is Gamma(N, 1), N from 1 to 2e5: PIT p **0.91** (0.21) |
| `--rng` | the counts' residuals between frames, across, up, both diagonals and two instances: worst \|r\| **0.0017** against 0.0052 (0.011 against 0.021) |
| `--phd` | 20,310 isolated dark-emission events read off the picture: the pulse heights' mean **1.0069** and variance **1.0272** (+0.99σ, +1.37σ), chi-square against Exp(1) p **0.62**; the spot keeps **0.921561** of an event's light in its centre pixel, as the 64 lp/mm spot predicts, to **3.6e-7** |
| `--halo` | one lit pixel on black: the rim at **+0.74**, **+0.88** and **+1.91 px** from 2 × gap at 100, 200 and 400 µm (tolerance 2.5, 3.5, 6.5 px), **+0.23**, **+0.79**, **+0.78 px** at 200, 300, 500 µm at 320×180 |
| `--abc` | the screen's mean **0.24969–0.24975** of the display before and after a 100× step (the limit is 0.25; ±1%); settled within 10% in **0.800**, **0.783** and **0.775 s** at 30, 60 and 120 fps; ln g at common times within **5.2e-5** (tolerance 7.4e-4); a torch on 1% of the frame dims the background **10.9857×** against the frame means' **10.9858×** |
| `--bsp` | the gated photocathode's current from the counts: **8e-8 A** at 10 and 100 lux, within **6.2e-6** of the limit (tolerance 6.4e-5); the ungated current at 0.1 lux to **8.7e-6** |
| `--phosphor` | the decay time from one flash's spill into the next frame: P43 **0.5211–0.5212 ms**, P45 **0.6514–0.6515 ms**, at 30, 60, 120 and 240 fps, within **5.4e-5** of the source (tolerance 1e-3); the screen's colour on the patent's xy to **3.7e-6** |
| `--fixed` | the honeycomb's spectral line at **33.00** DFT bins against the lattice's 32.84, in all three directions; its depth in each third of the frame **0.0086–0.0110** of the light (0.0079–0.0100 at 320×180) against the strips' area share 0.0106 (tolerance 0.0038 and 0.0047) |
| `--alpha` | alpha = mix(α, 1, Mix) to **3e-8**; a transparent pixel sends only the dark emission (λ to **2e-9**); Mix 0 the clip bit for bit. On two of Arena's own alpha clips, white painted under every transparent pixel changes **0** output bytes. v0.1.1: premultiplied grey 0.5 under an alpha ramp sends α × the grey's light to **2.7e-4** (tolerance 6.8e-4; v0.1.0 was **0.76** short) |
| `--resize` | 1280×720 → 320×180 mid-transition: the phosphor's spill **0.130436** against a run never resized **0.130435**; the brightness control's gain identical for 60 frames |
| `--clock` | a host clock at 4.99e8 ms against one from 0: **0** of 14,745,600 values differ; seconds and milliseconds clocks settle on the right unit |
| `--glstate` | v0.1.1: a host with 41 state items of its own (blend, program, textures on six units, draw and read framebuffers, renderbuffer, pixel pack/unpack buffers and alignment among them) through three frames, a repeat and another instance's InitGL and DeInitGL: **0** not put back, **0** GL errors, the picture drawn (v0.1.0: 8 not put back, 4 GL errors, an empty picture) |
| `--repeatguard` | v0.1.1: 90 frames with a step in the light, each drawn three times at one host time, against drawn once: **0** of 22,118,400 values differ, ln g by **0**, 180 draws taken as repeats (v0.1.0: 15,887,178 differ, ln g 2.19 out); a clock standing still steps the tube 12 times in 20 draws (the first, then every draw past 8); the plugin's one-channel count buffer gives the harness's four-channel picture bit for bit |
| `--construct` | v0.1.1: the process's first constructor **0.009 ms**, the next 20 at worst 0.003 ms (limit 1 ms), no log folder made; InitGL makes it under a path with a quote and a space (v0.1.0's shell `mkdir -p` made nothing there) |
| `--tube` | the halo kernel against a Monte Carlo of the mechanics (4 million landings each at six radii): chi-square p from **0.019** to 0.998 |
| `--pipe` | 2.5 frames in, exactly 2 out; bad cues and settings refused; a closed stdout (`\| head -c 1`) exits 1, not 141 |
| `--negative` | **28** deliberately wrong models, **28** caught (v0.1.1 adds a draw at the host's last time stepping the tube again) |
| mutation | **40** one-character mutants of the shipped GLSL and C++, **40** caught |
| Arena presets | v0.1.1: the preset XML compiled in is what `presets/arena.json` says (the preset kit's `build . --check`) |
| `tools/sweep.py` | all **7** controls measurably change the picture |
| shaders | all 9 compile through `glslc`, not merely through Apple's driver |
| the bundle | universal (`x86_64 arm64`), exports `plugMain`, ad-hoc signs; `oxbow` reads `SW Intensifier` / `IT01` / `effect` and renders through it |

Render cost, from verify.sh's v0.1.1 run on 5 December 2026 with other work sharing the
machine, at the defaults over the harness's card: GPU time **0.88 ms** a frame at 720p
(worst 1.08), **1.32 ms** at 1080p (worst 1.91) and **3.88 ms** at 4K (one run; worst 4.85).
The pass buffers take **22 MiB** at 720p, **48 MiB** at 1080p and **191 MiB** at 4K (v0.1.0:
506 MiB at 4K). What part of the time each pass takes, and the CPU's time a frame, were not
measured. macOS only.

### Not established

- **Chosen, not measured:** the objective (f/1.2, transmission 0.9), the brightness control's
  limit (3 cd/m²) and response time (0.2 s), the gated photocathode's current limit (80 nA),
  the size of a multifibre (0.45 mm, derived) and both depths of the honeycomb. No source for
  any of them was reached.
- **The halo's share** (7.4% of photoelectrons) rests on one reading of a patent's sentence;
  the other reading (η) makes it **2.7×** stronger. Nothing measures it off the picture: the
  harness measures the rim and that the ring is there.
- **Gain is dead above the brightness limit**, over the top three quarters of its range at
  the defaults. Faithful to a tube, but it reads as a dead slider; a later version may
  relabel it or let it move the limit.
- **The default light, 0.1 lux,** is where the median demo clip brings the brightness control
  in. It was measured, not judged in a show, and a darker default would be noisier and more
  dramatic.
- **Some clips never reach the limit:** Resolume's nearly black Bass 001 doesn't engage the
  brightness control even at 100 lux, the top of Light Level.
- **No round eyepiece field.** A real scope shows a circle; here the whole frame is
  photocathode. An option for it may come later.
- **Back-scatter is assumed Lambertian**; the photocathode sees luminance only (no spectral
  response); both phosphors are single exponentials.
- **Resolume's alpha.** From v0.1.1 the plugin treats the colour it's handed as
  premultiplied, the fleet's working fact for what Arena hands an effect; v0.1.0 treated it as
  straight, which is what Arena's DXV demo clips decode to through ffmpeg. Neither has been
  checked with this plugin in Arena on an alpha clip. A pixel whose colour is above its alpha
  (an additive pixel, which the demo clips have) is capped at full brightness.
- The defaults were measured on the demo clips through `--pipe`, not looked at in a show.
- The presets were recalled and drawn in Arena as stills, never watched moving.
- No Preset control and no OpenFX port.

## Browser demo

**<https://intensifier-demo.stoatworks-labs.com/>** is SW Intensifier in a web page: every
control with its own name, group and default, over the kit's generated clips or a picture or
video of yours (decoded in the page, never uploaded). The eight passes are the plugin's own
GLSL, spliced unedited (`demo/tools/check_shaders.py`, run by `tools/verify.sh`). What runs
them (the tube's frame factors, the halo's kernel, the clock, the buffers and every uniform) is
a JavaScript port, and `demo/tools/crosscheck/` runs it and `ittest --pipe` on the same frames
with the same seed: on this Mac, 16 runs of 12 frames at 960 × 540 came out identical to the
byte, the control texel float for float (v0.1.0; v0.1.1's run at 480 × 270, 5 December 2026,
differed by one byte in the starlight run, by one level). It is a demo, not the plugin, and
says what it leaves out: a frame is the display's refresh, each frame is drawn once (so the
repeat guard isn't ported), and the page has never been compared on another GPU. Its clips are
premultiplied, which from v0.1.1 is what the plugin assumes too.

## Build

macOS (universal: Apple Silicon and Intel):

```bash
git clone --recursive <this repo>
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

The last one copies `Intensifier.bundle` into `~/Documents/Resolume Arena/Extra Effects`.
Restart Arena and it's under Effects as **SW Intensifier**.

## Building and testing

```bash
OXBOW=/path/to/oxbow tools/verify.sh
```

That's the whole lot: shader hygiene and `glslc`, a fresh universal build with no warnings,
the bundle's architecture, plist and ad-hoc signature, a host's view of it through `oxbow`
(required), every check at two rasters and again on the software renderer, the alpha check on
Arena's demo clips (required), the pipe, the negative controls, the mutants, the sweep for
dead controls, the "Arena presets" step (the compiled-in preset XML is what
`presets/arena.json` says) and the render cost. CI (`ci.yml`) builds on macOS and Windows and runs the
checks that need no GL; the pixel checks need a GPU, so this script is where they run.
`CLAUDE.md` lists the checks one by one; `./build/ittest --all` runs them all.

Render a frame of your own:

```bash
./build/ittest --out /tmp/intensifier.png --set "Light Level=0.4" --set "Photocathode=Gen 2"
```

Run a clip through it:

```bash
ffmpeg -nostdin -i in.mov -f rawvideo -pix_fmt rgba - | ./build/ittest --pipe --fps 30 --size 1280x720 | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 30 -i - out.mov
```

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under `presets/arena/`, which
is committed and compiled into the plugin, and `tools/verify.sh` checks it is current.

## License

MIT. See [LICENSE](LICENSE) and [ATTRIBUTIONS.md](ATTRIBUTIONS.md).

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->
