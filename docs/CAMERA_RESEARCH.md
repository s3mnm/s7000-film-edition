# Nikon COOLPIX S7000 research notes

## Confirmed project context

- Camera: Nikon COOLPIX S7000
- User-reported firmware: V1.0
- SD card: 8 GB
- Host computer: MacBook Pro M3 Pro
- SD card reader: available

These details are user-provided and should be re-confirmed on the camera before firmware work.

## Third-party research lead

The repository [Fast0n/S7000-Firmware-Mod](https://github.com/Fast0n/S7000-Firmware-Mod) documents analysis of the S7000 firmware and claims the following for its V1.1 image:

- iCatch SP5K platform
- MIPS32 little-endian CPU
- ThreadX operating system
- SUNP BURN FILE firmware container
- Firmware image not encrypted
- JPEG and photo pipeline hooks
- A factory RAW sensor-data save function
- A custom menu and frame drawing before JPEG compression

These are findings reported by that project's author. They have not yet been independently reproduced in this project.

## Firmware version mismatch

The third-party patch profile identifies an exact Nikon V1.1 input image by size and SHA-256. The reported camera currently runs V1.0. Never feed a V1.0 image to a V1.1 patch profile or alter the expected hash to force acceptance.

The immediate research task is to understand Nikon's official version history and determine whether the camera's current firmware should remain untouched while host-side research proceeds.

## Image pipeline questions

1. Where is the full-resolution image buffer available before JPEG compression?
2. Is the buffer in YUV, RGB, Bayer or another representation at each stage?
3. Which image blocks are used by autofocus, exposure, preview and JPEG encoding?
4. Can a transform run without starving the camera's real-time tasks?
5. Does the live preview share the same buffer or use a separate lower-resolution path?
6. Can the final JPEG be transformed while EXIF metadata and orientation remain correct?
7. Is there sufficient memory and processing time for a per-pixel transform?
8. Can the original pipeline be selected without side effects?

## First engineering hypothesis

Prototype colour transformations on exported sample images first. Then compare:
- 3D LUT lookup
- per-channel tone curves
- colour matrices
- highlight/shadow roll-off
- saturation and channel-specific adjustments

A firmware implementation must account for the S7000's exact pixel format, stride, bit depth, buffer ownership and timing. None of these should be guessed from a screenshot or a JPEG alone.
