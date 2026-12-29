# B2F

**Boot to Fennec (B2F)** is a community project modernizing the Firefox OS / Boot to Gecko (B2G) codebase for current open-web and mobile development.

This repository is an early fork of Mozilla's archived B2G build meta-project. It is not yet a bootable, modern OS release. The original build scripts target obsolete Android, Gecko, and Gaia revisions and supported devices.

## Project status

B2F currently contains the original B2G build orchestration. Modernization work will proceed in stages:

1. Replace obsolete source and toolchain assumptions.
2. Establish reproducible builds and automated checks.
3. Separate the build system from the historic supported-device list.
4. Update Gecko and Gaia dependencies to maintained open-web technology stacks.
5. Add a modern, supported reference target.

## Scope

The primary goals are to:

- preserve the open-web application model;
- document what can be realistically maintained or replaced;
- prefer modern Linux, Android, web, and build-tool interfaces;
- avoid representing experimental work as a supported release.

## Repository layout

- `config.sh` selects source manifests and syncs the historical component repositories.
- `build.sh` configures and builds Gecko, Gonk, Gaia, and device support.
- `setup.sh` initializes the build environment.
- `test.sh` contains the original test entry points.
- `scripts/` and `tools/` contain build and device helpers.

## Contributing

Development should begin with documentation, build-system portability, and dependency inventory. Avoid adding support for an arbitrary hardware target until the source stack is reproducible and the supported toolchain is documented.
