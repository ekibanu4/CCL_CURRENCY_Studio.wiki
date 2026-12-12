# Building and sharing

## Build the project

1. Review the inclusion checkboxes in **Package contents**.
2. Save the project JSON and its .assets directory.
3. Choose a build name, output directory and **ZIP**, **Folder** or **Both**.
4. Click **Build** and wait for completion.

The output contains **CurrencyFramework-Core.zip** and your named **Project Pack**.
Core is shared by all packs. A pack contains its own currencies, artwork and
generated quest/frame resources. Folder mode keeps intermediate archives under
BuildHistory/FolderArchives; distribute the ready package, not build history.

<!-- screenshot:studio-build.jpg -->
[![Build controls: output location, package name and ZIP / Folder / Both. This example has passed Validate data; automatic installation is off.](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-build.jpg)](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-build.jpg)

*Build controls: output location, package name and ZIP / Folder / Both. This example has passed Validate data; automatic installation is off. Click the image for full size.*

## ZIP layout

Studio 2.0.1 writes modular game archives with one outer directory:

```text
CashCleanerSimulator/
  Binaries/Win64/ue4ss/Mods/CurrencyFramework/...
  Content/Paks/~mods/...
```

Internal manifests remain relative to the inner game directory. Do not move
individual files around or mix output from different builds. Share the generated
ZIP intact so its manifest and packaged assets stay consistent.

## What to publish

Share your **Project Pack ZIP**, a short description, its required Core version
and links to Core and UE4SS. State which currencies/series it provides and whether
it replaces native artwork. Include appropriate artwork credits/permissions.

The editable project is useful for collaborators, but players install the Project
Pack. Image ZIPs and source-code ZIPs are different downloads. Keep the project
JSON plus .assets in your authoring backup.

## Updating an existing pack

Open the saved project or use **Open selected pack** on its installed version.
Keep its package/currency identities and rebuild. A package rename preserves the
saved Project Pack ID. Use **New package** when you intend to start a new identity.

If you open all installed packs into one workspace, its build produces **one new
combined Project Pack**, not separate updates of every source pack. Resolve the
overlapping installed packs when deploying that result.

Next: [Installing and deploying](https://github.com/ekibanu4/CCL_CURRENCY_Studio/wiki/Installing-and-Deploying).
