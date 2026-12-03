<h1 align="center">Fabfilter Volcano 4 - Multi-Mode Audio Filter Plugin on Windows 10/11</h1>

<p align="center"><i>Fabfilter Volcano 4 is a multi-mode audio filter plugin made by FabFilter for mixing, mastering, and sound design. It gives you eleven filter types, flexible modulation, and per-band routing inside a single interface. Producers, mix engineers, and sound designers on Windows 10 and 11 use it to shape tone and movement in their tracks.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2b8a3e?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Fabfilter Volcano 4 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://foster-manish.github.io/fabfilter-volcano-4/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Fabfilter Volcano 4

Fabfilter Volcano 4 is a VST, VST3, and AAX audio filter plugin from FabFilter that runs inside your DAW on Windows. Unlike a stock EQ that only cuts or boosts fixed bands, Volcano 4 offers eleven distinct filter types, from clean analog-style curves to aggressive screaming peaks, so you can choose the character of the filtering itself. It also lets you drag and drop modulation sources onto filter parameters, which is what separates it from a plain static filter.

The plugin was built for studio mixing and sound design work with recorded audio, virtual instruments, and bus channels. On Windows it loads as a standard plugin inside your DAW or hosting software, alongside your other effects in the same session. You use it anywhere you would reach for a filter: shaping drum loops, adding motion to pads, taming harshness on vocals, or sweeping a mix bus over time.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Not required | Not required |
| Storage | 200 MB free space | 500 MB free space |
| Plugin format | VST3 or VST2, 64-bit DAW | VST3, AAX, or VST2 in a 64-bit DAW |

## What It Does

* Filters audio through eleven different filter types, each with its own tonal character.
* Applies low-pass, high-pass, band-pass, and notch filtering with adjustable slope and resonance.
* Accepts drag-and-drop modulation from LFOs, envelopes, and MIDI sources onto any filter parameter.
* Routes the signal across multiple filter bands with parallel and serial configurations.
* Offers selectable oversampling to reduce aliasing when resonance is pushed hard.
* Synchronizes filter movement to your project tempo through its modulation sources.
* Displays a live frequency response curve that updates as you adjust bands and modulation.

## Why It's Useful

When you have a static filter on a synth pad, the sound stops moving after the first few bars. Volcano 4 lets you drop an LFO onto the cutoff so the tone breathes on its own, without a separate automation lane. That is the difference between a sound that feels alive and one that sits flat in the mix.

Filtering a harsh vocal or a bright cymbal is often about finding one narrow problem area. With its flexible band routing, you can set a notch on the problem frequency while a gentle shelf handles the rest, all in the same plugin. Doing that with two separate EQ instances means more clicks and more CPU, and the two curves cannot interact.

Sound designers reach for Volcano 4 because the filter types themselves add character. A screaming resonant peak on a drum loop gives an edge that a clean digital filter will not, and you can sweep it with modulation while the loop plays. Oversampling keeps that aggressive filtering from turning into harsh digital aliasing when you push it.

## Getting Started

1. Download the Volcano 4 installer from the FabFilter site and run the executable, then accept the plugin formats the installer offers.
2. Open your DAW and rescan plugins if it does not detect Volcano 4 automatically, then add it to an insert slot on a track.
3. Load a loop or instrument on the track and play it, then drag one of the filter nodes in the display to set a starting cutoff.
4. Drag an LFO from the modulation panel onto a filter frequency control so the sound moves.
5. Click the band routing buttons to try serial or parallel mode and confirm the change in the display.

## Common Tasks

**Sweep a filter over a build-up.** Add Volcano 4 to a synth or bus, drag an envelope follower onto the cutoff, and route a rising automation curve into the same control. The filter opens as the section builds, and the display shows the curve moving.

**Remove a harsh frequency on vocals.** Set a band to a tight notch, click the band node in the display and drag it to the offending frequency. Drop the gain and raise the resonance slightly, then compare against the bypass button to confirm the fix.

**Add movement to a pad.** Load an LFO, set it to sync mode, and drop it onto the cutoff with a slow rate. Adjust the modulation amount slider on the parameter until the tone breathes at the tempo you want.

**Parallel-filter a drum loop.** Switch routing to parallel, set one band to low-pass and another to high-pass, and balance the two with the band level controls. The result keeps the low body while adding a filtered high layer.

## FAQ

### Does Volcano 4 work as a standalone application?

No, Volcano 4 is a plugin only. It needs a VST3, VST2, or AAX compatible host such as a DAW or plugin host to load and run.

### Can I use Volcano 4 on more than one computer?

Yes, your FabFilter license covers activation on multiple machines under your account. You manage activations from the FabFilter user area.

### How many filter bands can I run at once?

Volcano 4 supports up to four filter bands, each with its own type, slope, and routing. You can run them in serial or parallel depending on the band routing setting.

### Does oversampling change the sound of the filter?

It changes how much aliasing you hear when resonance is high. Oversampling cleans up the high end of aggressive filter sweeps, though it costs a little more CPU.

## Notes

FabFilter and Volcano are trademarks of FabFilter B.V. Windows is a trademark of Microsoft Corporation. This page is an informational overview and is not affiliated with or endorsed by FabFilter.