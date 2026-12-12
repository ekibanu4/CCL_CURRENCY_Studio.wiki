# Creating a pack

## Start a new project

1. Run Studio and choose **New package**.
2. Give the package a name that players can recognize.
3. Choose **+ Add currency** and enter its name, code, symbol and conversion rate.
4. Add banknotes and/or coins, then configure optional quests and frames.
5. Review **Package contents** and save the project before building.

A project can include one currency or several. Separate one-currency packs are
convenient when players should choose which currencies to install.

## Currency identity

The currency code identifies its money; the display name is the readable label.
Use a distinct code/series for a genuinely different currency or banknote series.
Studio manages the package identity automatically, so changing the package's display
name does not create a new Project Pack.

Keep existing currency IDs, series and denominations stable when updating money
already present in saves. Renaming an identity does not migrate saved money.

Set the conversion rate deliberately. Our example NOK project uses **1:1**. The
editor lets authors choose the rate appropriate for their gameplay setup.

<!-- screenshot:studio-currency-settings.jpg -->
[![Currency identity, name, symbol, conversion rate and optional counter icon.](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-currency-settings.jpg)](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-currency-settings.jpg)

*Currency identity, name, symbol, conversion rate and optional counter icon. Click the image for full size.*

## Edit a standard currency

Use **Edit game currency...** for **USD, EUR, GBP or JPY**. Replace artwork on an
existing banknote or add a denomination within that currency. This preserves the
native currency entry instead of creating another T3 selection for it.

To make a collectible version of a value, enable **Collectible** on that banknote.
Regular and collectible versions can have different artwork.

## Review what will be included

**Package contents** lists currencies, notes and coins with inclusion checkboxes.
Exclude anything you do not want to distribute. Select an item to inspect its
artwork, including UV sides when supplied.

<!-- screenshot:studio-package-contents.jpg -->
[![Use the inclusion checkboxes, then select a denomination to preview its pictures.](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-package-contents.jpg)](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-package-contents.jpg)

*Use the inclusion checkboxes, then select a denomination to preview its pictures. Click the image for full size.*

## Save an editable project

Use **Save project**. Keep its **JSON file and accompanying .assets directory**
together when moving or backing it up. The project retains pictures and settings
needed for later editing; the exported Project Pack ZIP is the file players install.

Next: [Banknotes and coins](https://github.com/ekibanu4/CCL_CURRENCY_Studio/wiki/Banknotes-and-Coins) or [Building and sharing](https://github.com/ekibanu4/CCL_CURRENCY_Studio/wiki/Building-and-Sharing).
