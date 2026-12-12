# Banknotes and coins

## Banknote artwork

Select a currency, open **Banknotes & ribbons**, and add a denomination.
Supply these four pictures:

| Picture | Purpose |
| --- | --- |
| Front | Normal front side |
| Back | Normal reverse side |
| UV Front | Front under UV light |
| UV Back | Reverse under UV light |

Recommended size: **1008 x 430 pixels per picture**. PNG is a convenient format.
Use the previews and image viewer to check orientation and cropping. If a note
intentionally has no UV artwork, use the corresponding no-UV option.

For an existing native note, Studio can retain the game's original UV artwork
instead of requiring replacement UV pictures.

<!-- screenshot:studio-banknotes-uv.jpg -->
[![Banknote artwork: Front and Back above UV Front and UV Back.](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-banknotes-uv.jpg)](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-banknotes-uv.jpg)

*Banknote artwork: Front and Back above UV Front and UV Back. Click the image for full size.*

## Pack ribbons

Choose the **Pack ribbon** option for the denomination. Native game colors can
be reused, or choose a custom color. An optional grayscale ribbon image can also
be supplied; recommended size is **341 x 114 pixels**. The game tints the mask
with the selected color. A perfect banknote pack contains **100 banknotes**.

<!-- screenshot:studio-banknote-ribbons.jpg -->
[![Denomination controls, ribbon color and the optional grayscale ribbon mask.](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-banknote-ribbons.jpg)](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-banknote-ribbons.jpg)

*Denomination controls, ribbon color and the optional grayscale ribbon mask. Click the image for full size.*

## Coin artwork and relief

Open **Coins**, add a denomination and select one of the **15 included native
shapes**. Supply **Front**, **Back** and optional **Rim** artwork.

Use the selected shape's example and contour guide to position the pictures.
The templates can be viewed and saved, so you can draw within the correct bounds.
Follow the dimensions shown by that template instead of assuming all shapes use
the same placement.

<!-- screenshot:studio-coin-shapes.jpg -->
[![Select a native coin shape and open its drawing template.](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-coin-shapes.jpg)](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-coin-shapes.jpg)

*Select a native coin shape and open its drawing template. Click the image for full size.*

Optional grayscale **Height Front / Height Back** images add relief. A missing
height image leaves that side flat. **Generate heights from pictures** makes an
approximate relief map from the artwork; Studio composes the required atlas and
normal map. This is an artistic approximation, not a reconstruction of real depth.

<!-- screenshot:studio-coins.jpg -->
[![Coin front/back pictures and optional grayscale height-image fields.](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-coins.jpg)](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-coins.jpg)

*Coin front/back pictures and optional grayscale height-image fields. Click the image for full size.*

## Coin roll wrappers

Under **Roll wrappers (optional)**, choose a perfect-roll wrapper for each coin
denomination and a shared mixed-roll wrapper for the currency. Preview the image
and use the saveable **512 x 512 drawing guide** or blank template.

Leave a wrapper empty or choose **Clear** to retain automatic wrappers. Rolls
contain **20 coins**. The native sorter's occupied outlets keep their denomination
until a full roll is emitted; other denominations may need another pass.

<!-- screenshot:studio-roll-wrappers.jpg -->
[![Optional perfect-roll artwork for the selected denomination and mixed-roll artwork for the currency.](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-roll-wrappers.jpg)](https://raw.githubusercontent.com/wiki/ekibanu4/CCL_CURRENCY_Studio/images/studio-roll-wrappers.jpg)

*Optional perfect-roll artwork for the selected denomination and mixed-roll artwork for the currency. Click the image for full size.*

Next: [Quests and collection frames](https://github.com/ekibanu4/CCL_CURRENCY_Studio/wiki/Quests-and-Collection-Frames).
