# Gearmulator MTS-ESP

Experimental microtonal versions of **NodalRed2x**, **JE8086**, and **OsTIrus**, based on a Gearmulator development snapshot from shortly before the 2.2.28 release (upstream revision [`83480f3`](https://github.com/dsp56300/gearmulator/commit/83480f3cf64390524cbbfad40bd7575c2bb017b4)). Global MTS-ESP tuning follows chords and held notes.

Not an official Gearmulator release: please report problems with these builds here, not to The Usual Suspects. The repository is kept as it is, and no further builds are planned.

## Mac downloads

**[The test version, v0.1.0-mts-test](https://github.com/SpacekidLabs/gearmulator-mts-esp/releases/tag/v0.1.0-mts-test)**

Apple Silicon (arm64), macOS 11+, AU and VST3. Native hosts only; no Intel build.

- [NodalRed2x MTS Test](https://github.com/SpacekidLabs/gearmulator-mts-esp/raw/refs/tags/v0.1.0-mts-test/Downloads/NodalRed2x-MTS-Test-macOS-arm64.zip)
- [JE8086 MTS Test](https://github.com/SpacekidLabs/gearmulator-mts-esp/raw/refs/tags/v0.1.0-mts-test/Downloads/JE8086-MTS-Test-macOS-arm64.zip)
- [OsTIrus MTS Test](https://github.com/SpacekidLabs/gearmulator-mts-esp/raw/refs/tags/v0.1.0-mts-test/Downloads/OsTIrus-MTS-Test-macOS-arm64.zip)

See [installation and firmware requirements](INSTALL.txt). You must supply compatible firmware; ROMs and personal presets are not included. These developer builds are ad-hoc signed and not notarized. Musical testing is complete; not every DAW has been tested.

## Build and source

[Build instructions](Source/BUILD.txt) · [Changes](Source/CHANGES.txt) · [Source](Source/gearmulator)

Dependencies are vendored. Source packages omit development notes and local firmware test fixtures.

## Credits and licenses

Gearmulator by The Usual Suspects; MTS-ESP by ODDSound; MTS-ESP support in these instruments by [SpaceKidLabs](https://spacekidlabs.com). This is a modified experimental build, with separate names and plug-in IDs. Gearmulator and these changes are under the [GNU GPL, version 3](LICENSE). See [licenses](Licenses) and the original notices retained throughout the source.
