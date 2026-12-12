# Troubleshooting

## Core is installed but no custom money appears

Core contains the shared runtime, not currencies. Install at least one Project
Pack and start the game again. Check Studio's installed inventory and last startup
status. Image packs and source-code ZIPs are not installable currency packs.

## CashCleanerSimulator is nested twice

The new ZIP already includes that directory. For manual extraction select its
parent **Cash Cleaner Simulator**. In Studio Settings select the inner directory
with **Binaries** and **Content**; the installer handles the wrapper.

## A pack is skipped or conflicts with another

Check the inventory/startup status and **Core settings...**. Two packs should not
provide conflicting currency IDs/tags. Choose the wanted version and use the
replacement workflow rather than leaving both installed.

Authored limits are **96 banknote identities and 96 coin designs** per package and
across loaded Framework packs. Core priority controls which packs are considered
first; other packs follow alphabetically. Oversized/conflicting packs are skipped
and the loader continues to later packs.

The complete bill and coin palettes each have **128 positions**, including native
money and other mods. The remaining 32 positions beyond the authored budget must
also cover native money; they are not 32 additional mod-only slots. Regular and
collectible artwork for one banknote value shares its denomination slot.

## A project has missing images

Restore its .assets directory beside the saved JSON. Keep those files together
when copying projects. You can also open an exported Project Pack in Studio and
save a new editable project from it.

## New notes show wrong artwork after an update

Close the game and check for leftovers from a combined installation or an older
build. Use Studio's migration/backup/install tools rather than overlaying unrelated
partial files. With Vortex, ensure the old mod entry is disabled and deploy the
complete replacement. Keep existing currency identities.

## Where are my backups and settings?

Compiled Studio keeps working data under **CashStudioData** beside the EXE.
Install/cleanup operations report their backup location. Preserve the backup before
attempting recovery; do not edit the original save merely to fix package layout.

## Reporting a problem

Include the Studio/Core versions, installation method, installed pack names,
exact error and the steps that reproduce it. A screenshot of the installed
inventory/startup status and relevant UE4SS log lines is useful. Do not post
credentials or private save files publicly.

[Repository and issue tracker](https://github.com/ekibanu4/CCL_CURRENCY_Studio)
