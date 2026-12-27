# PoE2 item filters

Filters for the [ItemHighlight](https://github.com/APXEOLOG/GameHelper2-ItemHighlight) plugin of GameHelper2. They mark items you already have, in your stash and inventory, with a price or the orb to use next.

| Filter | What it marks |
|---|---|
| [tablets.json](tablets.json) | Prices of rare tablets with all 10 uses, and which orb to use on the others |
| [waystones.json](waystones.json) | Prices of Tier 15 and 16 waystones by their totals, maps that suit some content, and when to use an Exalted or a Vaal Orb |

Both are for the Conquerors of Wraeclast league. The `updated` line at the top of each file is the day the prices were collected.

## Subscribe

You need ItemHighlight 0.7.0 or newer.

1. Open the inventory in the game and click **Highlight**.
2. In the **Filters** tab, click **Tablets** or **Waystones**, or paste the link to one of the files above and click **Look up**.
3. Click **Subscribe**. New versions arrive by themselves within about an hour.

## Reading the marks

- Prices are in Chaos: roughly what the 5th cheapest listing asks. `?` means that few or none sold, or that it wasn't checked.
- Colors go by price: S from 250 Chaos, A from 100, B from 40, C from 15, D from 5. Cheaper items get no price.
- Point at an item to see why it is marked.
- Orb hints are rules like all others. To get only the prices, switch off the "orbs" group in the **Rules** tab.

## Make your own

[Writing a filter](https://github.com/APXEOLOG/GameHelper2-ItemHighlight/blob/main/docs/FILTERS.md) describes the format, with examples and lists of ids. It also works as instructions for an AI assistant. Any https link to a file works, so you don't need this repository for it.

Prices are estimates from trade listings and go out of date quickly. Check an expensive item yourself before you sell it.

The rules are generated, so please open an issue instead of editing the files.
