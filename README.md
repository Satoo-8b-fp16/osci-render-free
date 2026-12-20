# Unofficial Windows Builds Based on osci-render / v2.9.9.3

**Unofficial free Windows builds of the open-source projects [osci-render](https://github.com/jameshball/osci-render), sosci and osci-motion, compiled from their public source code.**

### What's in this repository
| Program | What it is | Where in the source |
| --- | --- | --- |
| **osci-render** | The full synthesizer. It turns 3D objects (`.obj`), SVG images, text, Lua scripts, GIFs and Blender scenes into audio that draws on an oscilloscope, with effects, modulation, MIDI and DAW automation. The source supports standalone, VST3 and AU builds. | `osci-render.jucer`, `Source/` |
| **sosci** | The visualizer-only product: a software oscilloscope display for audio, without the synthesizer. | `sosci.jucer` |
| **osci-motion** | A standalone app for making motion graphics and music videos for an oscilloscope. | `osci-motion.jucer` |

> **Not affiliated with the original author.** These builds are not made, signed, endorsed, or supported by the author of osci-render. See [Trademarks and affiliation](#trademarks-and-affiliation).

## Why is this free?

osci-render is an open source project under the GPL-3.0 license. In the source code, the premium features are switched on by a build setting (`OSCI_PREMIUM=1`). The paid releases are prebuilt and packaged by the original author. This repository compiles the same source code with the premium setting on, using GitHub Actions, and shares the result for free under the same GPL-3.0 license.

That means you get the premium feature set, built from the same code, without buying the packaged download. You can read the build steps in [`.github/workflows`](https://github.com/Satoo-8b-fp16/osci-render_FREE/blob/develop/.github/workflows) and see exactly how each file is made.



## Download

Go to the **[Releases](https://github.com/Satoo-8b-fp16/osci-render_FREE/releases)** page and download one of the zip files from the latest release:

| File                                  | What it is                                                                                    | Version  |
| ------------------------------------- | --------------------------------------------------------------------------------------------- | -------- |
| `osci-render-windows-x64-premium.zip` | osci-render with all premium features turned on                                               | 2.9.7.4  |
| `sosci-windows.zip`                   | sosci, the visualizer-only app                                                                | 1.4.7.4  |
| `osci-motion-windows.zip`             | osci-motion, a standalone app for making motion graphics and music videos for an oscilloscope | 0.1.2.12 |

> Based on upstream release **v2.9.9.3**.

## How this differs from the official release

- Not made, signed, or supported by the original author. Windows SmartScreen may warn about an unknown publisher.
- No official installer, license activation, or automatic updates. New versions appear on this repo's Releases page and may lag behind the official release.
- Please don't report bugs from these builds to the original author.

## Commercial use

The original author sells the packaged premium version and has stated on the official store page that premium is required for commercial use. These unofficial builds are distributed under the GPL-3.0 license and come with no official license, activation, or support. If you use osci-render commercially, please check the author's terms. If you'd like to support development, you can buy the official version at [osci-render.com](https://osci-render.com).
