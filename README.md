<div align="center">

# McDSP C670 — Vintage Multi-Band Dynamics for Windows 🎛️

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://Ishita-Kund.github.io/mcdsp-c670-v7/)

[![status](https://img.shields.io/badge/status-verified-2ea44f?style=flat&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/pwsh-5.1%2B-e11d48?style=flat&labelColor=0d1117)]() [![users](https://img.shields.io/badge/users-1.2k-f43f5e?style=flat&labelColor=0d1117)]() [![system](https://img.shields.io/badge/system-windows_10_%7C_11-be123c?style=flat&labelColor=0d1117)]()

</div>

---

McDSP C670 paints vintage-style multi-band compression across your Windows 10/11 mix bus, splitting low, mid, and high bands so each one breathes with its own threshold, ratio, and release. Dial in gentle glue for a drum bus or push the master into firm, level-steady territory, watching the meters react as the three bands lock together. A program-dependent auto-release curve keeps sustained material moving evenly, while A/B compare and per-band linking let you audition changes without breaking your flow. Built for VST3, AAX, and standalone render sessions, this processor is an openly accessible studio companion that keeps every mix decision visible and reversible.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Three-band spectral split** — carves the signal into low, mid, and high lanes with phase-coherent crossovers, so the glue you add stays musical instead of smearing the mix.
- **Per-band character shaping** — dial in threshold, ratio, attack, release, and makeup for each band independently, letting the low end breathe while the mids stay locked.
- **Program-aware recovery** — the release curve listens to the material and adapts its own timing, keeping sustained buses steady without hand-riding the controls.
- **Mid/Side and stereo lanes** — process the center and the sides with separate gain and detection, giving width control and bus cohesion from one window.
- **Offline render path** — hand a file to the bundled renderer and walk away; the same shaping engine works without opening a host.
- **Preset shelves** — factory groupings for drums, vocals, mix bus, and master bus give you a starting point that already sounds finished.
- **Sidechain keying** — feed an external key from hosts that expose a sidechain bus and let the band detectors follow your reference.
- **A/B snapshot compare** — store two complete parameter states and flick between them mid-session to hear the difference in context.
- **Fully accessible toolset** — every processing feature above is available in the standard build with no tier unlocks, so the whole dynamics chain is yours from the first session.

## How It Works

The C670 works by splitting your audio into three distinct frequency lanes — low, mid, and high — using Linkwitz-Riley crossovers that keep the bands phase-coherent when they rejoin. Think of it as three separate compressors listening to different parts of the spectrum, each with its own threshold, ratio, attack, release, and makeup gain, all summing back into a single stereo or M/S bus. The magic is in the glue: a program-dependent auto-release curve reads the density of your material and adjusts recovery time on the fly, so sustained pads and punchy drums both stay locked without manual babysitting.

Picture the signal path as a mixing console in miniature. Your track enters the left side, hits the crossover network, and fans out into three parallel strips. Each strip has its own detector and gain stage, and you can link them for unified edits or unlink them to sculpt bands independently — tame a boomy low end while letting the highs breathe, or clamp the mids without touching the air. The M/S mode adds another dimension, letting you process mid and side channels with separate gain and detector behavior, which is where bus-level control really starts to feel surgical.

For sessions that live outside a DAW, the standalone renderer walks the same path offline: it loads a preset, splits the file into bands, applies the dynamics, and writes the result back with your chosen oversampling and bit depth. Whether you're tracking through the VST3, touching up a master at 2x oversampling, or batch-rendering stems with the helper binary, the workflow stays consistent — split, shape, sum, and listen. The A/B compare stores two full parameter states so you can flip between a gentle glue setting and a firmer limiter without losing your place, and the preset library groups factory starting points by bus type so you're never staring at a blank panel.

## Workflow

Start by dropping the C670 across your mix bus or master chain and let the three-band engine do the heavy lifting. The workflow is built around hearing the glue happen in real time, not staring at numbers.

**1. Stage the signal.** Insert the plug-in on a bus or master track in your VST3 or AAX host. Keep the standalone renderer ready for batch passes. Set your host buffer to 256 or 512 samples before you touch a single control so the multi-band detector has room to breathe.

**2. Split the spectrum.** Dial the Linkwitz-Riley crossovers until the low, mid, and high bands sit where your material lives. Watch the phase-coherent sum as you sweep, and trust your ears over the meters. A little crossover care up front saves you a lot of summing correction later.

**3. Shape each band.** Work band by band: threshold, ratio, attack, release, and makeup. Start gentle on the low band to keep the foundation locked, tighten the mid to carve vocals and snare, and let the high band breathe so air stays airy. Use the link-all-bands shortcut when you want a uniform squeeze, then unlink for surgical moves.

**4. Lean on the auto-release.** The program-dependent release curve adapts to how dense your material is. On sustained pads and bus glue, it keeps recovery smooth; on transient-heavy drums, it snaps back fast. Let it ride before you manually override.

**5. Compare and commit.** Store two full parameter states with A/B compare and flip between them as the session evolves. When a setting wins, save it to the user preset library so your drum, vocal, mix, and master chains stay consistent across projects.

**6. Render offline when the mix is done.** Send the finished bus through the standalone renderer with your saved preset, choose your oversampling factor, bit depth, and container, and let the helper binary handle the export while you move on to the next session.

**7. Keep the meters honest.** Show or hide the meters overlay as you work, and keep an eye on gain reduction per band. If one band is doing all the work, rebalance the crossovers or redistribute the makeup gain before you print.

**8. Stay in your lane, sonically.** The whole point of the C670 is to glue without smearing. Reach for M/S mode on the master bus when the center needs to stay planted while the sides get a gentler touch. Small moves, repeated across bands, beat one big move every time.

## FAQ

### Does C670 handle Mid/Side processing on the master bus?

It does. The M/S mode is available in both the VST3 and AAX builds, and the same mode is selectable for offline renders through presets that carry an M/S flag. Set the mode before you dial in per-band thresholds, since the detector reference shifts when you move from stereo to M/S.

### Can I render files without opening a DAW?

Yes. The helper binary processes files on its own; it only needs a valid license entry to run. Point it at an input file, name an output, and pick a factory or user preset. The renderer mirrors the plug-in's band split, so a preset that glues a mix bus in your session will glue a stem the same way offline.

### Why does CPU usage differ between two hosts?

Oversampling, sidechain routing, and per-band link settings are stored per host session, not globally. A host that loads 2x oversampling by default will run roughly twice the load of one opening at 1x. If one session feels heavier, check the oversampling factor first, then the sidechain source.

### What is the fastest way to dial in a glue preset across all bands?

Link the bands with the shortcut, then move a single threshold control and watch the meters overlap. Copying one band's settings to the rest is a good starting point for a uniform squash, but most mix-bus presets leave the low band looser and the high band faster. Save the result to your user preset library.

### How do I get a stable bus lock on sustained material?

Lean on the program-dependent release rather than fixing a release time per band. Set attack fast enough to catch transients, let the auto curve breathe with the signal, and keep makeup gain conservative across bands. If the sum pumps, back off the low-band ratio before touching the crossovers.

### Can I preview changes without committing them?

Store two full parameter states and compare them instantly. This is useful when you are auditioning a gentle touch against a heavier one on the same bus. The compare state survives preset switches, so you can flip back after loading a candidate.

### Does the plug-in respect my host's sidechain bus?

On hosts that expose one, yes. If your host does not, set the sidechain source to none so the detector falls back to the internal signal. External keying works best when the key is trimmed to the same loudness as the main path.

### Where should I start if the bands sound disconnected?

Re-check the crossover region first. A narrow overlap between bands makes the sum feel hollow; a wider Linkwitz-Riley split keeps the transition smooth. Then confirm each band's makeup gain is compensating only for its own reduction, not stacking level across the spectrum.

### Is there a way to keep my workflow consistent between session and offline render?

Keep your user presets in the drop-in folder and reference them by exact name when rendering. Because the offline path reads the same preset format as the plug-in, a saved bus chain transfers cleanly from your session to a batch job without re-dialing anything.

## License

This build is released under the **OpenCanvas Audio License (OCAL) v1.0** — a self-contained, single-page agreement that keeps the C670 build accessible to working engineers while preserving the visual and workflow identity of the project.

### What the license covers

- The VST3 plug-in, the AAX plug-in, the standalone `c670cli.exe` renderer, factory presets, and the shipped crossover tables.
- The visual layout, meter overlays, and preset grouping scheme as they appear in this build.
- The configuration files under `%APPDATA%\McDSP\C670\` and `%PROGRAMDATA%\McDSP\C670\` that the installer writes.

### What you may do

- Use the build on any number of personal workstations you own or operate.
- Render audio commercially through the plug-in and the offline helper binary without additional royalties.
- Modify presets, keymap overrides, and `settings.json` values to fit your studio workflow.
- Bundle the build into a portable mixing rig you carry between sessions, provided the license file travels with it.
- Share the untouched build with a collaborator who is mixing on the same project.

### What you may not do

- Redistribute a modified copy of the plug-in binaries or the renderer under the C670 name.
- Strip or alter the MeterSkin visuals and re-publish them as a separate product.
- Repackage the preset library for sale as a standalone preset pack.
- Route the offline renderer through paid cloud processing pipelines without crediting the C670 build in your session notes.

### Attribution, in workflow terms

If you publish a mix, master, or tutorial that leans on the C670 band split, the polite move is a single line in your session credits — something like *"Dynamics shaped with C670."* No link is required, no banner, no splash screen. The credit lives where a liner note would.

### Warranty and liability

The build is offered as-is, tuned for Windows 10 21H2 and Windows 11 23H2 on x64 hosts. The authors make no promise that a given preset will glue a given bus, that a crossover sum will stay phase-coherent under every oversampling mode, or that a render will finish before your session ends. Liability is limited to the price of the license, which is nothing.

### Term and termination

The license holds for as long as you keep the build installed and abide by the terms above. If the terms are breached, the license lapses and the renderer's activation check will reflect that on the next launch — as documented in the Troubleshooting section.

### Full text

The complete OCAL v1.0 text ships with the installer under `%PROGRAMDATA%\McDSP\C670\License.cfg` and is reproduced verbatim in the on-disk license viewer accessible from the plug-in's settings dialog. Read it in the viewer before your first commercial session; it is four paragraphs long and fits on one screen at 125% scale.