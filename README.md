# Adventure Packager

**Adventure Packager** lets you export a Foundry VTT Adventure as a ZIP file and bring that bundle into another Foundry installation or world. The bundle contains the Adventure data together with the local files referenced by it, so the Adventure and its assets can be moved as one package.

## What you can do

- Export an Adventure from a Foundry Adventure Compendium into a ZIP file.
- Include referenced user-data files in the bundle. These are included by default.
- Optionally include assets stored in other modules through the module settings.
- Import a ZIP bundle into a selected, unlocked Adventure Compendium.
- Choose whether to overwrite an Adventure with the same ID, import it with a new ID, or cancel.
- Set the destination folder used for imported assets in the module settings.

## Export an Adventure

1. Open the **Compendium Packs** tab in Foundry VTT.
2. Open the Adventure Compendium containing the Adventure you want to package.
3. Open the context menu for that Adventure and select **Bundle and export**.
4. Adventure Packager creates a ZIP file and downloads it to your computer.

The ZIP contains the Adventure data and the referenced files selected by your asset settings. User-data files are included by default. Assets stored in add-on modules can be included by enabling the corresponding option in the module settings. Files from Foundry Core, the game system, and external URLs are not bundled by default.

## Import a bundle

1. Open the **Adventure Compendium** where the Adventure should be stored. Make sure the Compendium is unlocked and can be edited.
2. Select **Import bundle** in the Compendium header.
3. Choose the Adventure Packager ZIP file.
4. If an Adventure with the same ID already exists, choose **Overwrite**, **Use new ID**, or **Cancel**.

The Adventure entry is added to the selected Adventure Compendium. Its bundled files are uploaded to the configured asset folder (the default is `imported-adventures/assets`). Original asset filenames and their relative subfolder structure are retained. The Adventure's file references are updated to point to the imported files.

## Put the Adventure into a world

Importing a ZIP bundle restores the Adventure entry to an Adventure Compendium; it does not by itself place all of the Adventure's contents into the active world. To do that, use Foundry's built-in **Import Adventure** action on the restored Adventure. Foundry then imports the Adventure's supported documents into the world, such as Scenes, Journals, Actors, Items, Roll Tables, and Playlists.

Scene settings and other document data are carried with the Adventure as stored in the source compendium. This includes lighting and other scene properties that are actually present in the source Adventure. Any missing source data, unavailable files, or dependencies on modules and game systems cannot be recreated automatically.

## Asset filenames with spaces or special characters

Asset filenames are restored as real filenames, including spaces and supported non-ASCII characters. For example, a track named `319 Keeper of Time.mp3` is restored with spaces rather than being saved literally as `319%20Keeper%20of%20Time.mp3`. Existing bundles that contain URL-escaped ZIP entry names remain importable.

## What is improved compared with the earlier Adventure Bundler

- **Original filenames are kept.** Assets are no longer renamed to generic names such as `asset_0` or `asset_1` during export.
- **Folder structure is preserved.** Relative subfolders are kept in the ZIP and recreated when the bundle is imported.
- **File references are relinked.** The imported Adventure points to the restored asset locations.
- **Name conflicts are handled safely.** If two files would otherwise overwrite one another, a suffix is added only where needed.
- **Older bundles remain supported.** ZIP bundles made with earlier versions that use generated asset names can still be imported.
- **Foundry V14 support is declared.** The current package metadata identifies Foundry V14 build 14.371 as the verified target.

## Important notes

- Keep a backup of your Foundry user data before importing or overwriting Adventures.
- The destination Adventure Compendium must be unlocked and writable.
- Assets from add-on modules may require those same modules to be installed in the destination world. Check the relevant permissions and licenses before sharing third-party assets.
- An Adventure can only restore the scene settings and documents that were included in its source data. Check the imported Adventure in Foundry before relying on it in a session.
