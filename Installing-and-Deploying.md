# Installing and deploying

Players need **UE4SS + Core + at least one Project Pack**. Core alone adds no money.
Studio is optional for players who install already-built packs.

Close the game before installing, removing or updating Framework packages.

## Install through Studio

1. In **Settings**, select the inner **CashCleanerSimulator** directory containing
   **Binaries** and **Content**.
2. Open **Game installation** and choose **Install ZIPs...**.
3. Install the Core ZIP, then your chosen Project Pack ZIPs. Several packs can be
   selected together.
4. Alternatively use **Install latest build** or **Install folder...** for exported
   build output. **Install automatically after build** is available for local work.
5. Refresh the inventory and check the installed packs. After a game launch,
   refresh again to see the last recorded startup result.

Studio 2.0.1 accepts wrapped and older flat archives. It writes to the selected game
directory without duplicating the outer CashCleanerSimulator level. Installation
uses backups and checks currency identity conflicts before writing.

<!-- screenshot:studio-installation.jpg -->
[![Game installation lists the shared Core and installed Project Packs. Use Install ZIPs or Install latest build to deploy your output.](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-installation.jpg)](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-installation.jpg)

*Game installation lists the shared Core and installed Project Packs. Use Install ZIPs or Install latest build to deploy your output. Click the image for full size.*

## Install through Vortex

Use a compatible **Cash Cleaner Simulator Vortex extension**. Add the **Core ZIP**
and each selected **Project Pack ZIP** as separate mods, then enable and deploy
them. Install UE4SS separately as required by your game setup.

The new archives include CashCleanerSimulator/ for the extension to deploy.
If Vortex manages your previous combined mod, disable/remove that old entry before
deploying its modular replacements. Retain your original archive or saved Studio
project so all wanted currencies can be rebuilt if necessary.

These instructions describe the supported archive layout. The packaging checks
validate ZIP structure and Studio deployment; they are not a Vortex UI test.

## Install manually

Extract new Core and Project Pack ZIPs into **Cash Cleaner Simulator**, the parent
of the existing **CashCleanerSimulator** directory:

```text
.../steamapps/common/Cash Cleaner Simulator/   <- extract here
  CashCleanerSimulator/
    Binaries/
    Content/
```

Do not extract a wrapped ZIP into the inner directory: that produces the wrong
CashCleanerSimulator/CashCleanerSimulator path. Older flat ZIPs instead target
the inner directory; Studio 2.0.1 handles both formats automatically.

## Removing packs

Use the installed pack's remove action to remove one Project Pack. **Clean
framework...** removes Core and all Framework packs, with a backup. Studio cleanup
preserves save files and other mods, but saved money still needs its currency
definitions to be installed when you continue that save.

For Vortex-managed files, manage their removal through Vortex so they are not
unexpectedly restored by a later deployment.

Next: [Migrating and updating](https://github.com/ekibanu4/CCL_CURRENCY_Studio/wiki/Migrating-and-Updating).
