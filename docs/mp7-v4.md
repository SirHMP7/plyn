# MP7 V4

Private-fork experiment for LG OLED77G39LA, firmware 43.22.04 / webOS 11.2.0 (marketed as webOS 26), Samsung HW-Q995GC and an existing working DTS Restore Plus installation. No firmware, kernel, NAS or stable Plyn installation changes are required.

## Reproducible build

The dedicated workflow [.github/workflows/plyn-mp7-v4.yml](../.github/workflows/plyn-mp7-v4.yml) reconstructs upstream commit `7c099f1449c9b7e1d5eba706459d8cb33ccaa1c3` with the original V2 and V3 patches, then applies the MP7 delta. Every embedded patch is SHA-256 verified. Host regression tests precede the ARM IPK job. The latter uses the verified patch, checks the package manifest/ELF and emits the source patch and checksum with the IPK. No release is published automatically.

## Playback policy

NotOffered means the original URI is no longer offered for the attempt; it is not evidence that eARC cannot carry TrueHD. When Force Direct Play and DTS restoration are active, preserve the native failure rather than retrying via a prohibited fallback. For eligible embedded subtitles, allow native selection without demanding the server burn the subtitle. Native track lists are checked against source language/codec/identity; if metadata is incomplete, a bounded ordinal fallback requires the same subtitle count and no conflicting native metadata. Audio/subtitle changes reopen the URI when necessary while retaining the source selection and position. Force mode intentionally does not silently convert audio. External subtitle sidecars and formats not offered by the native backend are not guaranteed. Native track order, actual rendered subtitles and receiver bitstream acceptance must be validated on the physical TV.

The prior HBR caps, DTS restore checks, and DTS:X / DTS-HD identity handling remain in place. The diagnostic Feed PTS difference is not a measurement of audible A/V delay; no artificial zero is substituted.

## Interface and defaults

Poster columns selectable 6 / 8 / 10 / 12, default 10; adaptive label size; technical resolution / DV or HDR / audio-channel and codec / SDH markers where Plex provides them. These identify source metadata, not measured soundbar output. Fresh MP7 state defaults to Forced / Original / Experimental and declines the two unanswered optional privacy questions; explicit later choices are retained.

## Install / rollback / updates

Separate fixed ID `com.beb.plxnative.mp7`, independent state file `plxstate.mp7`; launcher title MP7 Media. The upstream trademark file reserves the Plyn name and artwork for upstream so the fork has a distinct MP7 logo. Existing packages and their state are not to be removed or overwritten. Roll back simply by launching the existing stable/V2/V3 app, or uninstall MP7 only. Upstream self-update is disabled for this identity; update manually only from successful builds of this workflow. Future upstream changes must be reviewed/rebased and regression-tested before adoption.

## Hardware acceptance (not covered by host CI)

Same film, same source: TrueHD Atmos with no subtitles, embedded SRT and embedded PGS; then DTS-HD MA, DTS:X, DD and DD+ Atmos; switch between tracks and subtitles at the same playback position. Check visible subtitle identity and receiver format, rather than only the app's input codec. CI passing does not certify receiver output, subtitle rendering or lip sync on proprietary webOS media services.
