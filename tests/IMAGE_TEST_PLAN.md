# Image processing test plan

## Test scene categories

Use user-owned photographs or original test captures. Keep originals unchanged.

1. Daylight landscape with sky, foliage and deep shadows.
2. Portrait in soft daylight, including a range of skin tones.
3. Indoor tungsten and mixed LED lighting.
4. High-contrast scene with bright highlights and dark shadows.
5. Night scene with point light sources.
6. Neutral grey card and colour chart under controlled illumination.

## Capture controls

Record:
- camera mode and scene mode
- ISO
- shutter speed
- exposure compensation
- white balance
- focal length / zoom position
- image size and JPEG quality
- flash state
- lighting and time of day

Keep exposure and white balance consistent when comparing the stock and processed images.

## Output checks

- Image opens and decodes correctly.
- Dimensions and orientation are correct.
- No unexpected crop or frame overlay.
- Highlights and shadows remain usable.
- Skin tones are evaluated separately from landscapes.
- No severe colour banding or clipping.
- EXIF metadata is preserved where expected.
- The untouched original remains byte-for-byte unchanged when dual-save is enabled.

## Comparison process

Create side-by-side and difference images on the host computer. Do not overwrite source captures. Keep a record of parameter versions and processing commits for reproducibility.
