# osci-render / sosci — Free Windows Builds

**Unofficial Windows builds of [osci-render](https://github.com/jameshball/osci-render) and sosci, compiled from the project's public source code.**

## Why is this free?

osci-render is open source under the GPL-3.0 license. In the source code, the
premium features are switched on by a build setting (`OSCI_PREMIUM=1`). The paid
releases are prebuilt and packaged by the original author. This repository
compiles the same source code with the premium setting on, using GitHub Actions,
and shares the result for free.

That means you get the premium feature set, built from the same code, without
buying the packaged download. You can read the build steps in
[`.github/workflows`](.github/workflows) and see exactly how each file is made.

## How this differs from the official release

- Not made, signed, or supported by the original author. Windows SmartScreen
  may warn about an unknown publisher.
- No official installer, license activation, or automatic updates. New versions
  appear on this repo's Releases page and may lag behind the official release.
- Please don't report bugs from these builds to the original author.

## Download

1. Open the [Releases](https://github.com/Satoo-8b-fp16/osci-render-FREE/releases) page.
2. Download the latest build.
3. Extract the files and run the `.exe`.
