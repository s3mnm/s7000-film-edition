# Host-side tools

Initial tooling will be designed to run on macOS and Python 3.

Planned utilities:
- firmware metadata and SHA-256 inspection (read-only)
- test image loading and comparison
- LUT and parameter-file generation
- image processing prototypes
- output metadata checks

No tool in this directory currently patches or installs camera firmware. Any future firmware tooling must use explicit model/version checks and refuse unknown firmware inputs.
