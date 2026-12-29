# Safety and recovery

## Current decision

No experimental firmware will be installed as part of the initial research phase.

The S7000 modification reference project explicitly documents that there is no confirmed recovery method for a camera that no longer starts. If the camera still boots, that project describes reinstalling the original firmware through the camera's firmware menu. This is not a guarantee that every failed modification is recoverable.

Reference: https://github.com/Fast0n/S7000-Firmware-Mod/blob/main/docs/recovery.md

## Known risks

- A validly structured firmware image can still fail at runtime.
- The camera's normal firmware updater does not prove that arbitrary modified code will boot.
- The reference project's patch profile is for an exact Nikon V1.1 firmware file, not the reported V1.0 installation.
- Updating stock firmware from V1.0 to V1.1 is a separate operation from installing a custom modification and should not be casually combined with experimentation.
- Hardware recovery methods mentioned in third-party research are unverified for this camera and must not be treated as an emergency plan.

## Required controls before any future flash decision

1. Confirm the exact camera model and firmware revision from the camera's own firmware screen.
2. Obtain firmware only from Nikon's official support/download channel.
3. Preserve the untouched original file and calculate SHA-256.
4. Verify the exact firmware file expected by any patcher; do not bypass hash checks.
5. Review every patch and confirm that bootloader, headers and calibration data are not unintentionally altered.
6. Test the patcher and generated image on copies and in an emulator where available.
7. Obtain independent evidence for a recovery route that applies to this exact camera.
8. Stop if the only recovery plan depends on the camera continuing to boot.

## Data privacy

A system dump may contain calibration information, device state, Wi-Fi credentials and user data. Do not upload a full dump or private photographs to a public repository. Redact logs and inspect them before sharing.

## Decision gate

Firmware installation remains **NO-GO** until the recovery risk has been explicitly accepted and a model-specific recovery strategy is sufficiently supported. A checksum match is necessary for file integrity, not proof of safety.
