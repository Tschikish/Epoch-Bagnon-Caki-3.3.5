# Bagnon Sorting Work

This fork adds an inventory sorting feature to Bagnon for WoW 3.3.5-era clients.

## User Entry Points

- `/sort` sorts the inventory bags.
- `/bagnon sort` and `/bgn sort` also start sorting.
- The inventory frame has a visible sort button in the top button row.

## Files Added

- `Bagnon/utility/itemSorter.lua`
  - Shared sorting engine used by the slash command and the UI button.
- `Bagnon/components/sortToggle.lua`
  - Small Bagnon-style button that starts inventory sorting.

## Files Modified

- `Bagnon/main.lua`
  - Registers `/sort`.
  - Adds the `sort` subcommand.
- `Bagnon/components/frame.lua`
  - Places the sort button in the inventory frame menu row.
- `Bagnon/utility.xml`
  - Loads `utility/itemSorter.lua`.
- `Bagnon/components.xml`
  - Loads `components/sortToggle.lua`.
- `Bagnon/localization/localization.lua`
  - Adds help text, tooltip text, and sorter status/error messages.

## Current Sort Behavior

The sorter builds a move plan from live bag slots, then moves items with `PickupContainerItem`.

It refuses to sort when:

- the player is in combat,
- the cursor is already holding an item,
- any relevant item is locked,
- a move fails and leaves an item on the cursor.

Normal bags are sorted together. Specialty bags are sorted internally as separate regions so the addon does not attempt invalid moves between incompatible bag types.

## Current Ordering Model

The sorter uses a hybrid semantic heuristic:

- Non-material items are placed from the top of the visible bag layout.
- Profession/gathering materials are placed at the end/bottom of the visible bag layout.
- Empty space, when present, remains between the top group and the bottom material group.

Top-group ordering currently prioritizes:

- quest items,
- weapons and armor,
- consumables,
- glyphs,
- recipes,
- containers,
- miscellaneous items.

Material ordering currently tries to group by name-derived family first, then progression:

- cloth: linen, wool, silk, mageweave, runecloth, netherweave, frostweave,
- leather and hides,
- ore, bars, and stone,
- herbs,
- enchanting dusts, essences, shards, and crystals,
- gems separated into their own material family.

Consumables include some extra grouping:

- healing/health potions,
- mana potions,
- restoration/rejuvenation potions,
- rage/energy potions,
- protection/resistance potions,
- utility potions such as swiftness, speed, invisibility, and free action.

## Known Limitation

The WoW API does not provide a full profession progression taxonomy through `GetItemInfo`.

For live bag items, the addon mostly receives:

- item ID,
- name,
- quality,
- item level,
- required level,
- broad item type,
- broad item subtype,
- equip location.

That metadata is enough for rough grouping, but not enough to know every semantic progression. For example, Blizzard metadata can say that `Wool Cloth` and `Silk Cloth` are both trade goods/cloth, but it does not provide a universal "cloth tier" value.

The current code therefore uses heuristics based on item names and broad metadata. This will always have edge cases.

## Recommended Next Step

Move from heuristic sorting to data-driven sorting.

Add a file such as:

```text
Bagnon/utility/sortRules.lua
```

Example structure:

```lua
BagnonSortRules = {
  [2589] = {section = 'material', family = 'cloth', tier = 10},
  [2592] = {section = 'material', family = 'cloth', tier = 20},
  [4306] = {section = 'material', family = 'cloth', tier = 30},
}
```

The sorter should prefer explicit `itemID` rules first, then fall back to current heuristics.

Useful data sources:

- an in-game item dump command that records item metadata into SavedVariables,
- a WotLK server/core `item_template` export,
- curated manual rules for profession materials, consumables, recipes, gems, and gear.

For TrinityCore/AzerothCore-style databases, a useful export query would be:

```sql
SELECT
  entry AS itemID,
  name,
  class,
  subclass,
  ItemLevel,
  RequiredLevel,
  RequiredSkill,
  RequiredSkillRank
FROM item_template
ORDER BY class, subclass, RequiredSkill, RequiredSkillRank, ItemLevel, entry;
```

That export can be transformed into a Lua rules file, then manually improved for aesthetic ordering.
