# Migrating and updating

## From an old combined 1.x mod

Version 2 separates the previous combined mod into **Core + Project Packs**.
Back up your saves and keep the original package or editable project.

For an old installation managed manually or through Studio:

1. Close the game and select its inner directory in Studio Settings.
2. Choose **Game installation -> Migrate combined...**.
3. Studio creates a backup and converts the installed currencies into Core and
   **one migrated Project Pack**.
4. Refresh the installed inventory before launching the game.

Migration preserves the currency identities; it does not automatically split the
collection into a separate pack for each currency.

<!-- screenshot:studio-installation.jpg -->
[![The Game installation tab contains Migrate combined, Open combined and Open all packs, plus the installed inventory.](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-installation.jpg)](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-installation.jpg)

*The Game installation tab contains Migrate combined, Open combined and Open all packs, plus the installed inventory. Click the image for full size.*

## Replace a migrated pack with separate packs

Install **all the replacement packs you want to retain together**, and approve
replacing the overlapping migrated pack. Example: if it contains ten currencies,
select all ten replacements together when you want the complete set.

Replacing the combined pack with just one currency removes the combined pack's
other currency definitions from the installation. Keep the backup and retain packs
providing money already used in your saves.

## If Vortex manages the old mod

Open its old ZIP in Studio, save an editable project and build modular output.
Disable the old combined mod entry in Vortex, then deploy Core and the replacement
Project Packs. Do not keep Vortex redeploying the old combined installation over
the modular one.

## Open and combine older packages

- **Open combined...** reads an old installed combined mod or compatible source.
- **Open selected pack** makes one installed pack editable.
- **Open all packs** loads all installed packs into one editing workspace.
- **Import ZIPs...** adds existing combined/Project Pack ZIPs, including offline
  imports. Resolve differences using keep, replace or cancel.

Building an all-packs workspace creates one new pack. It does not independently
overwrite every original pack.

## Routine updates

Extract a new Studio distribution into a fresh folder and keep its complete files.
Updating the editor alone does not update installed Core or packs. Install the new
Core when required and rebuild/reinstall packs when their contents change.

Keep saved project IDs, currency identities and denominations stable. Studio 2.0.1
can read both old flat and new game-root ZIPs; the older 2.0.0 editor does not
understand the new wrapped archives.

Next: [Troubleshooting](https://github.com/ekibanu4/CCL_CURRENCY_Studio/wiki/Troubleshooting).
