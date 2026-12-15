<p align="center"><img src="icon.png" width="96" alt="Verus"></p>

# Verus

A bit-perfect music player and library for macOS and Windows. Verus plays SACD rips, DSD and
FLAC exactly as they were mastered, straight into your DAC, and tells you the moment anything
in the chain would change a sample.

Version 1.0 is free for personal use.

Website: https://michaelabrowne.github.io/VerusFree/

Privacy: https://michaelabrowne.github.io/VerusFree/privacy.html

The website, the user guide and the brochure are also in
[Deutsch](https://michaelabrowne.github.io/VerusFree/index.de.html),
[Español](https://michaelabrowne.github.io/VerusFree/index.es.html) and
[Français](https://michaelabrowne.github.io/VerusFree/index.fr.html).

## Download

Installers are on the [Releases](../../releases) page.

| System | File | Needs |
|---|---|---|
| macOS | `Verus_<version>_aarch64.pkg` (installer) or `.dmg` (disk image) | macOS 11 or later, Apple Silicon |
| Windows | `Verus_<version>_x64-setup.exe` | Windows 10 or 11, 64-bit |

## What it does

- **Nothing touches a sample the device can take.** A rate your DAC supports goes out exactly
  as decoded: CoreAudio hog and integer mode on the Mac, exclusive WASAPI on Windows.
- **Every conversion is visible.** DSD to PCM, a resample, a software volume: each is a stage
  in the signal path, and it turns the bit-perfect lamp off with a reason.
- **DSD goes out native.** DSD64 and DSD128 travel as DoP to any DAC that takes it.
- **The formats collectors have.** SACD ISO (stereo and multichannel, DST), DSF, DFF, Nero
  images, cue sheets, FLAC, ALAC, WAV, AIFF, and MP3, AAC and Vorbis for comparison.
- **A library for a real collection.** Artwork, corrections that survive rescans, merging of
  box sets, removable and network drives, folders watched for changes, one search across
  everything, lyrics, and an audio scan that measures each file's real bit depth and bandwidth.
- **In English, German, Spanish and French.**
- **Any browser on your network is a remote**, or a player of its own.

The [brochure](Verus-brochure.pdf) has the pictures, and the [user guide](Verus-user-guide.pdf) explains everything in detail.

| | Brochure | User guide |
|---|---|---|
| English | [PDF](Verus-brochure.pdf) | [PDF](Verus-user-guide.pdf) |
| Deutsch | [PDF](Verus-brochure.de.pdf) | [PDF](Verus-user-guide.de.pdf) |
| Español | [PDF](Verus-brochure.es.pdf) | [PDF](Verus-user-guide.es.pdf) |
| Français | [PDF](Verus-brochure.fr.pdf) | [PDF](Verus-user-guide.fr.pdf) |

## Installing

**macOS.** Open the installer (`.pkg`) and follow the steps: it closes a running Verus,
replaces an earlier version and leaves your library as it is. Or open the disk image (`.dmg`)
and drag Verus to Applications. Both are signed with an Apple Developer ID and notarised by
Apple, so they open like any other download.

**Windows.** Run the installer. It is not yet signed, so SmartScreen shows "Windows protected
your PC": choose More info, then Run anyway.

## Privacy

No account and no telemetry. The only requests Verus makes beyond your own network are
lyrics lookups for tracks that carry none (LRCLIB; a switch in Settings turns them off) and
the cover searches you ask for (MusicBrainz and the Cover Art Archive).

## Feedback

Problems and requests are welcome under [Issues](../../issues), or by mail to
michael@vigildq.com. Reports from unusual DACs and difficult rips are especially useful:
please say which system, which DAC and which kind of file.

## Licence

Verus is developed by Michael Browne. Copyright © 2026 Michael Browne. All rights reserved.
The applications are provided under the terms in [EULA.txt](EULA.txt); the libraries they
use are credited in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). The source code is
not part of this repository.
