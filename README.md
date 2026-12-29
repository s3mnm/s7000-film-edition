# S7000 Film Edition

A research and development project exploring selectable in-camera film looks for the **Nikon COOLPIX S7000**.

The goal is to make film-style colour rendering selectable on the camera itself, so a chosen look is applied during capture and saved directly into the JPEG. This project prioritizes reversibility, preservation of Nikon's original firmware, and repeatable image-quality testing.

## Current hardware

- Camera: Nikon COOLPIX S7000
- Reported stock firmware: V1.0
- SD card: 8 GB
- Development computer: MacBook Pro M3 Pro
- SD card reader: available

## Project status

**Research phase — no custom film-colour firmware patch is implemented or approved for installation.**

A public third-party project, [Fast0n/S7000-Firmware-Mod](https://github.com/Fast0n/S7000-Firmware-Mod), demonstrates extensive modifications for this camera, including a custom menu, RAW+JPEG capture, and image-frame processing. Its documented patcher expects the exact Nikon V1.1 firmware image. This project is independent research; no compatibility or endorsement is implied.

The existing third-party frame feature is not the same as film colour simulation. Kodak Gold, Portra, Classic Chrome and similar colour profiles remain goals to investigate, not existing features of this repository.

## Goals

1. Investigate the S7000 firmware format, update process, image pipeline and memory constraints.
2. Determine whether stock firmware V1.1 is a suitable research baseline while preserving a verified copy of the camera's current V1.0 state.
3. Prototype colour transforms outside the camera using sample images before considering firmware integration.
4. Investigate selectable camera-menu profiles and JPEG pipeline hooks.
5. Preserve an untouched-original capture option if technically feasible.
6. Document recovery limitations and test all changes before any real-camera installation.

## Safety: read before doing anything

**Flashing modified firmware can permanently brick the camera. There is no confirmed recovery procedure if a modified S7000 stops booting.**

- Do not flash experimental firmware during this research phase.
- Do not assume that a stock firmware file alone guarantees recovery.
- Keep original firmware files unmodified and record their SHA-256 checksums.
- Never use a firmware image for another camera model or variant.
- Never interrupt a firmware update.
- Do not publish camera memory dumps, calibration data, Wi-Fi credentials, private photos, or device-specific secrets.
- Do not install a patch unless its exact input firmware, output integrity, patch scope and recovery path have been independently checked.

See [docs/SAFETY_AND_RECOVERY.md](docs/SAFETY_AND_RECOVERY.md).

## Repository structure

- `docs/` — camera research, safety and development notes
- `firmware/` — instructions and metadata only; proprietary Nikon firmware is not included
- `profiles/` — planned simulation specifications
- `tools/` — host-side research and image-processing utilities
- `tests/` — image-quality and validation plans
- `samples/` — placeholder for user-owned test images; do not commit private originals without reviewing them

## Development approach

Start with non-invasive analysis and host-side image experiments. Only investigate firmware-level integration after the S7000 processing path is understood and a safe test strategy exists. No generated firmware is considered safe merely because it passes a checksum or patcher validation.

## References

- [Nikon COOLPIX S7000 support and downloads](https://downloadcenter.nikonimglib.com/en/products/220/COOLPIX_S7000.html)
- [Fast0n/S7000-Firmware-Mod](https://github.com/Fast0n/S7000-Firmware-Mod)
- [Third-party firmware architecture notes](https://github.com/Fast0n/S7000-Firmware-Mod/blob/main/docs/how-it-works.md)
- [Third-party recovery warning](https://github.com/Fast0n/S7000-Firmware-Mod/blob/main/docs/recovery.md)

This is an independent, experimental project and is not affiliated with or endorsed by Nikon.
