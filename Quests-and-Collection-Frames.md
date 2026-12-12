# Quests and collection frames

<!-- screenshot:studio-quests.jpg -->
[![Enable a story chain and configure its generated chapters. Select a chapter to edit it.](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-quests.jpg)](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-quests.jpg)

*Enable a story chain and configure its generated chapters. Select a chapter to edit it. Click the image for full size.*

## Random jobs

Registered currencies and denominations can appear in the game's random money
jobs. Currencies with coins are supported by coin activities and can add small
coin quantities to ordinary money shipments.

## Generate a story chain

1. Open **Quests** and enable story quests for the selected currency.
2. Set the chapter count.
3. Choose **Randomize all chapters** for a fresh preview, or randomize a selected row.
4. Review each row's amount, task, denomination, levels and containers.
5. Adjust any row you want to author manually, then save and build the project.

The normal default gives the **first chapter an entry level of 14**. Later chapters
unlock after the previous one without another level gate; individual levels can
be overridden in the chapter list. Automatic amounts increase through the chain.
Studio validates that the selected money can satisfy the amount and packaging.

Available banknote tasks include denomination sorting, clean/dry money, bound
packs, no counterfeit bills, no marked bills, no goo and no ink. A plastic-block
requirement is also available. Select incoming delivery and required return
containers from the supported game containers.

Shipments use the **native game money generator**, with **5-15% extra genuine
money** plus the selected contamination/marked/counterfeit additions. Keep the
quest preview: rebuilding a saved seeded project preserves its authored setup.

## Coin story quests

For a currency with coins, choose **Coin collection**. Suggested amounts are
**200-2,000 currency units**, requesting any coin denomination or one specific
denomination. Coin shipments use the native generator too. A banknote-only currency
does not need coin quests.

## Collection frames

Automatic frames collect a currency's denomination set. A separate collectible
frame is generated only when the currency includes collectible banknotes.

The **Collection Frame** editor supports custom artwork, note positions,
orientation, previews and shop icons. Multiple currencies can share a named frame
set. A custom regular frame displays both sides and accepts **two banknotes per
denomination**; a custom collectible frame accepts **one collectible per denomination**.
Automatic frames retain their existing behavior.

Next: [Building and sharing](https://github.com/ekibanu4/CCL_CURRENCY_Studio/wiki/Building-and-Sharing).
