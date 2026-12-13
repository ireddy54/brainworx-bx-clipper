<h1 align="center">Brainworx Bx Clipper - Waveshaping Clipper Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-1f6feb?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Brainworx Bx Clipper - clipper plugin, waveshaping, mid-side processing, mastering tool</i></p>

<p align="center"><img src="./assets/cover.png" alt="Brainworx Bx Clipper on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Grab the Installer</h2>

<p align="center">
  <a href="https://ireddy54.github.io/brainworx-bx-clipper/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Brainworx Bx Clipper

Brainworx Bx Clipper is a waveshaping clipper plugin from Brainworx for mixing and mastering, distributed in VST, VST3, and AAX formats. It combines an adjustable clipping curve with input and output gain staging and mid-side processing.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i3 or AMD equivalent | Intel Core i5 or AMD Ryzen 5 |
| RAM | 4 GB | 8 GB or more |
| GPU or network | No GPU requirement, one-time activation online | Stable broadband for license sync |
| Storage | 200 MB free for plugin files | 500 MB free |
| Host | VST3, VST2, or AAX compatible DAW | 64-bit DAW with AAX support |

## Recipes

### Recipe 1: Tame Peaks on a Drum Bus

Control transient spikes so the drum bus sits evenly before the limiter.

1. Insert bx_clipper on the drum bus as the last plugin before the limiter.
2. Pull the Input gain up until the waveform shows consistent peak clipping.
3. Set the clipping curve to a soft knee and adjust until transients round off.
4. Trim Output gain to match bypassed level with the A/B button.

**Gotcha:** Pushing Input too hard flattens kick attack, so clip in small increments and compare against bypass.

### Recipe 2: Clip a Master Bus Safely
​
Add controlled peak shaving to a full mix without dulling the top end.

1. Place bx_clipper after the mix bus compressor and before the final limiter.
2. Enable mid-side mode and set the clipping curve to a harder setting on the mid channel only.
3. Raise Input until peak LEDs just touch the clip threshold on loud sections.
4. Lower Output by the same amount you added on Input to keep loudness matched.

**Gotcha:** Over-clipping the side channel narrows stereo width audibly, so keep side clipping lighter than mid.

### Recipe 3: Shape a Bass DI with the Clipping Curve

Add harmonic grit to a bass DI so it cuts through a dense mix.

1. Insert bx_clipper on the bass DI track.
2. Select a harder clipping curve to generate odd harmonics.
3. Drive Input until the low-mid distortion becomes audible.
4. Blend with the dry signal in your DAW using plugin mix or a parallel bus.

**Gotcha:** Hard clipping on a DI can add fizz above 5 kHz, so follow bx_clipper with a low-pass if the top sounds brittle.

### Recipe 4: Match Bypassed and Active Loudness

Keep gain staging honest so clipping decisions reflect tone, not volume.

1. Load bx_clipper and note the Output gain value.
2. Toggle bypass and adjust Output until active and bypassed levels match by ear.
3. Re-check with your DAW meter on a looped section.
4. Save the matched setting as your default preset.

**Gotcha:** Perceived loudness shifts with clipping curve changes, so rematch Output after every curve adjustment.

### Recipe 5: Clip a Synth Pad in Mid-Side Mode

Soften a wide pad's peaks while preserving its stereo image.

1. Insert bx_clipper on the pad bus.
2. Engage mid-side processing and leave the side channel at near-zero clipping.
3. Apply moderate Input drive on the mid channel only.
4. Fine-tune Output per channel to balance center level against the sides.

**Gotcha:** Mid-only clipping thickens the center, so pull the side Output up slightly if the pad collapses.

### Recipe 6: Save and Recall a Clipping Preset

Store a repeatable clipping setup for a recurring mix template.

1. Dial in your clipping curve, input, output, and mid-side settings.
2. Open the preset menu in the plugin header and choose Save As.
3. Name the preset and store it in the bx_clipper preset folder.
4. Reload the DAW project and confirm the preset appears in the menu.

**Gotcha:** Presets saved outside the default folder may not appear in the menu until the plugin rescans.

## FAQ

### Does bx_clipper support mid-side processing on stereo tracks?

Yes, the mid-side control separates clipping between center and side channels, so you can shape each independently on stereo material.

### What plugin formats does bx_clipper install on Windows?

The installer places VST2, VST3, and AAX versions, so it works in most 64-bit DAWs that support those formats.

### Can I use bx_clipper before a limiter in a mastering chain?

Yes, placing bx_clipper before the limiter lets the limiter work less on peaks, which often reduces pumping.
​
### How does the clipping curve control change the sound?

The curve control sets the shape of the waveform ceiling, moving from soft rounding to hard flat-topping, which changes harmonic content.
​
## Notes

Brainworx and bx_clipper are trademarks of Brainworx Music and Media GmbH. Windows is a trademark of Microsoft Corporation. Plugin formats and host compatibility depend on the DAW and plugin version installed.

<!-- m:94fae7b001 -->

