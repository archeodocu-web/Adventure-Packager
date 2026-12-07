# Adventure Packager (Foundry VTT)

A compatibility-maintenance build of Adventure Bundler, packaged under the Foundry module ID `adventure-packager`. It imports and exports Foundry adventures with referenced assets included.

## Changes in 0.3.1

- The module manifest declares compatibility from Foundry V12 and marks Foundry V14 build 14.371 as the verified target. No maximum version is set.
- The runtime reports bundle version 0.3.1.

## Changes in 0.3.0

- Exported assets now keep their original filenames and relative folder structure.
- Import recreates the folder hierarchy inside the configured per-adventure asset directory and updates the adventure's references to those restored paths.
- Duplicate destination names receive a suffix only when needed; older 0.2.x ZIP bundles remain supported.

## Previous changes in 0.2.9

- Renamed the Foundry module ID to `adventure-packager` and the displayed title to **Adventure Packager**.
- Kept the 0.2.8 fix for the export-menu click failure (`Cannot access 'n' before initialization`).
- Retains the V14+ context-menu API (`label`, `onClick`) and the updated progress notifications from 0.2.7.

## Important: module ID change

Foundry treats `adventure-packager` as a new module, separate from the previous `adventure-bundler` ID. Existing settings stored under `adventure-bundler` are not automatically migrated. Remove or disable the old module folder before enabling this one, and enable **Adventure Packager** in each world. Keep a backup of the old module folder and your world data.

## Installation

1. Back up your Foundry user data and the existing `modules/adventure-bundler` folder.
2. Remove or move the old `modules/adventure-bundler` folder so Foundry does not load both versions.
3. Install the `adventure-packager` folder from this ZIP into `Data/modules/`.
4. Restart Foundry, then enable **Adventure Packager** in the world's module settings.

The Foundry compatibility declaration is package metadata; it does not by itself prove runtime compatibility. The JavaScript bundle is syntax-checked. The asset export/import flow has been tested with mocked ZIP and Foundry APIs for original filenames, nested folders, duplicate-name handling, updated document references, and compatibility with older `asset_N` bundles. The context-menu export callback was previously tested with mocked Foundry V14 and legacy arguments. A full live Foundry session test has not been run. Foundry's separate V1 Application deprecation warning originates from its own `AdventureImporter` class, not from this module.
