# Getting started

## Download the right files

| File | Use |
| --- | --- |
| CurrencyStudio-...-Standalone.zip | Ready-to-run Windows editor |
| CurrencyFramework-Core-...zip | Shared runtime installed in the game |
| A creator's Project Pack ZIP | Installable currencies and their assets |
| CurrencyStudio-...-Source.zip | Source and build instructions for reviewers/developers |
| Banknote/coin image ZIP | Pictures to import into Studio; not an installable mod |

Get the current Beta from the repository's [Releases](https://github.com/ekibanu4/CCL_CURRENCY_Studio/releases).
Install UE4SS separately using the game's UE4SS installation instructions.

## Start the editor

1. Extract the **complete Standalone ZIP** into a writable folder.
2. Run its top-level **CurrencyStudio.exe**.
3. Keep the DLLs, **Documents** and **CashStudioData** beside the EXE.
4. Open **Settings** and select the inner **CashCleanerSimulator** game directory.

The correct Settings directory contains **Binaries** and **Content**. Selecting a
game directory is needed for installation/inventory; you can author and export
ZIPs without installing the mod into a game.

The editor does not require a separate Python installation. Settings, temporary
files and backups stay under CashStudioData beside the EXE.

<!-- screenshot:studio-settings.jpg -->
[![Settings: select the inner game folder containing Binaries and Content.](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-settings.jpg)](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-settings.jpg)

*Settings: select the inner game folder containing Binaries and Content. Click the image for full size.*

## Folder names: the important distinction

```text
Cash Cleaner Simulator/             <- manual extraction destination
  CashCleanerSimulator/             <- select this in Studio Settings
    Binaries/
    Content/
```

New Core/Project ZIPs already contain the **CashCleanerSimulator/** directory.
Manual extraction therefore targets its parent. Studio's installer handles that
outer directory automatically. [Installation instructions](https://github.com/ekibanu4/CCL_CURRENCY_Studio/wiki/Installing-and-Deploying)
