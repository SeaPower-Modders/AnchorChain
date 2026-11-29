# AnchorChain

### [Read the user guide and documentation here.](https://seapower-modders.github.io/AnchorChain/)

## Unreleased

Anchor Chain 1.3.2 gives the Keel switch offer a "Don't show this again" button that dismisses the notice and saves the preference for future launches.
The GitHub release reuses the v1.3.0 preloader archive. The opt-out button was verified in Sea Power 0.9.3-261116 with that preloader.

## 1.3.1

Anchor Chain 1.3.1 temporarily disables the Keel migration notice while mouse input reports are investigated.

## Build and release automation

The **Build and release** workflow compiles both DLLs on every branch push and pull request. Runs on `main` upload `ACPreloader.zip` and `dev.zip`. To publish both ZIPs to GitHub Releases, push a tag such as `V1.2.0` that matches the project version on `main`.

# Included Software

This program's release files contain the umodified program BepInEx, licensed under LGPL v2.1. The source code is available here: https://github.com/BepInEx/BepInEx.
