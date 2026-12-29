# Development roadmap

## Phase 0 — Repository and safety foundation

- [x] Create project repository.
- [x] Record camera, firmware and host setup.
- [x] Document no-go conditions for firmware installation.
- [ ] Capture and record the exact firmware version from the camera.
- [ ] Create a private, offline backup plan for original user data.

## Phase 1 — Study the existing S7000 modification

- [ ] Review the patcher source and exact accepted firmware hash.
- [ ] Review profile entries related to image processing and frames.
- [ ] Identify JPEG pipeline hook points and buffer formats.
- [ ] Understand existing menu state storage and settings checksum.
- [ ] Review memory use and execution timing.
- [ ] Record differences between the reference project and our requirements.

## Phase 2 — Host-side film look prototypes

- [ ] Set up a Python image-processing workspace.
- [ ] Define a baseline input/output test set.
- [ ] Prototype Kodak Gold-inspired colour response.
- [ ] Prototype Portra-inspired softer skin and highlight response.
- [ ] Prototype muted Classic Chrome-inspired response.
- [ ] Prototype Ektar-inspired saturated response.
- [ ] Add neutral and monochrome profiles.
- [ ] Export non-destructive LUTs and parameter files.
- [ ] Compare output on varied lighting and skin tones.

## Phase 3 — Camera integration feasibility

- [ ] Estimate per-frame processing cost at the camera's full image resolution.
- [ ] Identify safe buffer ownership and release points.
- [ ] Determine whether live-view preview can reflect selected profile.
- [ ] Design menu entries and persistent profile selection.
- [ ] Decide whether JPEG-only, RAW+JPEG, or both can be supported safely.
- [ ] Test the processing engine in isolation before integration.

## Phase 4 — Validation and release gate

- [ ] Build automated host-side tests.
- [ ] Verify image dimensions, colour channels, EXIF and orientation.
- [ ] Compare output with Nikon's original JPEG path.
- [ ] Review firmware diff and patch scope.
- [ ] Establish a credible recovery procedure for this exact model.
- [ ] Make a documented GO/NO-GO decision before any flash.

## Release principles

- No unverified flash instructions.
- No promise of brick-proof restoration.
- Never replace the original firmware backup.
- Keep test images and calibration dumps private unless explicitly reviewed and sanitized.
- Label experimental profiles as inspired-by looks, not official film-stock emulations.
