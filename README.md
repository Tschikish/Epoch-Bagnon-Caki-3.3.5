# Bagnon-Caki

A modified Bagnon fork for WoW 3.3.5-era clients.

This fork currently focuses on adding an inventory sorting feature to Bagnon while keeping the original addon structure intact.

## Sorting Feature

Inventory sorting can be triggered with:

```text
/sort
/bagnon sort
/bgn sort
```

The inventory frame also includes a visible sort button in the top button row.

## Current Behavior

The sorter:

- sorts normal inventory bags together,
- keeps specialty bags sorted internally to avoid invalid item moves,
- places normal items from the top of the visible bag layout,
- places profession/gathering materials at the bottom/end of the visible bag layout,
- keeps empty space between the top group and bottom material group when bags are not full,
- blocks sorting in combat, while holding an item, or while item slots are locked.

The sorting model currently uses WoW item metadata plus heuristics for:

- gear,
- consumables,
- recipes,
- gems,
- profession materials,
- gathering materials.

## Known Limitation

WoW's `GetItemInfo` API does not expose a complete profession progression model.

For example, it can identify `Wool Cloth` and `Silk Cloth` as trade goods/cloth, but it does not provide a built-in "cloth tier" value. The current sorter uses heuristic rules based on item names, item level, required level, item type, subtype, and item ID.

For better results, the sorter should eventually use an explicit item rule dataset keyed by item ID.

## Documentation

More detailed notes are in:

```text
SORTING_NOTES.md
```

That file describes the implementation, current sort model, limitations, and possible next steps for a data-driven sorting system.

## Addon Layout

Main addon folders:

- `Bagnon`
- `Bagnon_Config`
- `Bagnon_Forever`
- `Bagnon_GuildBank`
- `Bagnon_Tooltips`

Sorting-related files:

- `Bagnon/utility/itemSorter.lua`
- `Bagnon/components/sortToggle.lua`
