# Necessary Items

Version `d2026.12.28.1`

Necessary Items adds a **Mark Necessary** entry to the inventory context menu,
next to SortingPlus's Favorite and Junk. Every item of a marked type then stays
in your inventory when you use the Move all button, a stack's move all or drop
all, Fast Transfer, companion Give All, SortingPlus's automatic junk selling,
the Unusable Parts Handler or, with a magazine mod, Quick Release. For
consumables, a second entry — **Necessary Load** — opens a popup where you
designate the exact number of items, remaining uses, or rounds to keep in your
inventory while letting excess move or drop normally. For non-consumable gear,
**Mark Item Necessary** gives the same protection to one particular item, such
as your own rifle or suit, without marking every other item of its kind. You
can still move, drop or sell a marked item one at a time when you really mean
to part with it. None of these marks change how your inventory is sorted.

## What it does

- Right-click an item in your inventory, a loot or stash screen, or a trade
  screen and choose **Mark Necessary**. Choose **Unmark Necessary** to remove
  the mark.
- The type mark applies to the whole item type: marking one medkit keeps every
  medkit of the same kind.
- On consumables, **Necessary Load** replaces **Mark Item Necessary** just
  below Mark Necessary. Once set, the entry shows your target count (for
  example **Necessary Load (3)**). See Necessary Load for consumables below.
- On non-consumable gear, **Mark Item Necessary** appears just below Mark
  Necessary, with **Unmark Item Necessary** to remove it. See Marking a single
  item below.
- Marked items (whether by Mark Necessary, Necessary Load, or Mark Item
  Necessary) show a short coloured tab along the top of their cell in your
  inventory and in stash, loot and trade lists. It moves aside for GAMMA's
  stack count and artefact condition. The colour says which marks the item has:
  green for Favorite, red for Junk, bone for Necessary, blue for Favorite +
  Necessary and magenta for Junk + Necessary. Equipment, belt and quick slots
  and the two trade offer panes show no tab.
- Marks and load targets are saved in your save file. Each save has its own set
  of marked types, Necessary Load targets, and marked items.
- Necessary works alongside Favorite and Junk: a type can be Favorite +
  Necessary or Junk + Necessary (with either Mark Necessary or Necessary Load).
  Favorite and Junk still control the sort order; Necessary only controls
  whether bulk and automatic actions may move the item.

Marked types, designated Necessary Load stock, and marked items stay with you
during:

- the **Move all** button (and its keyboard shortcut) in a loot or stash
  screen (for Necessary Load, excess beyond your target still moves);
- a stack's **move all**, including Ctrl bulk moves into a stash or a trade
  offer (in trade mode, items already placed in your sell offer no longer count
  as carried stock; for Necessary Load, excess in the stack still moves);
- **any Shift-hover transfer** with GAMMA's Fast Transfer, whether of a stack or
  of a single item (for Necessary Load on a stack with excess, only the excess
  is transferred in small batches while the kept load stays behind);
- a stack's **drop all** (for Necessary Load, only excess beyond your target is
  dropped);
- the **Quick Release** emergency backpack drop (needs a magazine mod, see
  Requirements);
- companion dialogue **Give All**, including its carry-weight check;
- SortingPlus putting Junk into the trade offer automatically when trade opens;
- the **Unusable Parts Handler** deleting, donating, selling or dumping parts;
- the auto-stacking in GAMMA's Auto-Stacking Items, which merges partly used
  items of one kind in your inventory and deletes the emptied ones: it leaves a
  kind alone while you carry a partly used item of it marked with Mark Item
  Necessary (consumables with a Necessary Load still consolidate partial uses
  inside your backpack because total remaining uses are preserved);
- the auto-stacking in Jack Harris's Anti Lag (GAMMA's development branch),
  which would otherwise merge partly used items with an open stash or body.
  Partly used items of a marked type, a Necessary Load type, or a kind with a
  partly used marked item stay separate there, even inside your inventory.

What it deliberately leaves alone:

- Single-item **Move**, **Drop** and manual selling still work on marked items
  and kept Necessary Load items. That is the intended way to part with one.
- Taking items out of a stash, a body or a trader is never blocked.
- It adds no sort category and never re-sorts your inventory.
- Other mods that honour SortingPlus's Favorite through their own settings keep
  doing so.

Necessary Load for consumables:

- **Necessary Load** appears on every eligible consumable in your inventory, a
  stash, a body or a trader (never on the repair screen), replacing **Mark Item
  Necessary**.
- Choosing **Necessary Load** opens a popup showing the item's name, the unit
  being counted (`items`, `uses`, or `rounds`) and your currently carried total,
  an edit field pre-filled with the current load (or your currently carried
  total, or `1` if you carry none), `-` and `+` buttons (hold Shift for `-10` /
  `+10`), and **Set**, **Clear** and **Cancel** buttons. Press **Enter** to
  accept (entering `0` clears the load) or **Escape** to cancel.
- Counts are always exact units, never boxes or packs:
  - single-use consumables count individual items;
  - multi-use consumables (such as multi-use medkits, water, repair/cleaning
    kits, matches and charcoal) count total remaining uses across all carried
    items of that section;
  - ammunition counts exact rounds (via `ammo_get_count()`), and ammo crafting
    components count exact pieces.
- Bulk actions keep enough items to satisfy **at least** the designated count.
  Items equipped in a slot, worn on the belt, or holding a legacy item mark
  count toward the load first; among the rest, the largest / highest-condition
  items are kept, with the tightest fit chosen for the remaining deficit so
  overshoot is minimised.
- **Necessary Load** and **Mark Necessary** are mutually exclusive on the same
  item type: setting a Necessary Load clears Mark Necessary, and setting Mark
  Necessary clears any Necessary Load. Both menu entries stay clickable on
  consumables so you can switch directly between them.
- Eligible consumables: food, drinks, cooked and raw mutant meat, mutant parts,
  medicine and drugs, repair and cleaning kits, crafting and repair parts and
  materials, single-use upgrade kits, wear-out disassembly tools (such as the
  Leatherman, Swiss knife and grooming kit), ammunition, hand grenades, mines
  and IEDs, fuel, matches, multi-use stoves, batteries and glowsticks.
- Non-consumable gear, keepsakes, workshop toolkits, attachments, artefacts and
  containers, magazines, backpacks, quest items, money, recipes, maps, camping
  gear and hideout furniture do not take a Necessary Load; they use Mark
  Necessary and, where eligible, Mark Item Necessary.

Marking a single item:

- **Mark Item Necessary** appears on a non-consumable item you carry when it is
  a kind that can take an item mark and its type is not already marked
  Necessary, since a type mark already covers every item of the type. **Unmark
  Item Necessary** appears on a marked item wherever it is listed: your
  inventory, a stash, a body or a trader (including any wear-out disassembly
  tool that still carries an item mark from an earlier save). Neither entry
  appears on the repair screen.
- The marked item leaves its stack and gets a cell of its own, with the same
  tab as a marked type. Unmarking puts it back into the stack.
- Every action listed above except auto-stacking keeps it back, exactly like a
  marked type, while identical unmarked items of the same kind move as usual.
  Auto-stacking works per kind instead, as described above.
- Items that can take an item mark: guns, grenade launchers and knives;
  binoculars; armour, exoskeletons and helmets; devices such as detectors,
  flashlights, night vision and your own PDA; artefacts and other belt items
  (including perk artefacts); workshop toolkits; keepsakes such as the watch,
  the photo, guitars, the harmonica and the field cooker; exoskeleton power
  units; scopes, silencers, underbarrel grenade launchers and other weapon
  attachments; artefact containers and the artefacts packed in them; and, with
  a magazine mod (see Requirements), magazines, mag pouches, side saddles and
  backpacks.
- Items that cannot: all consumables (which use **Necessary Load** instead),
  money, recipes, maps, tents and sleeping bags, lamps, NPC PDAs, quest items
  and hideout furniture. A type mark still works on all of these.

The mark belongs to that one item and follows it:

- through saving and loading, level changes and stashes, and in a trader's
  stock until the trader restocks;
- when the game rebuilds a gun, as it does when you fit or remove a GAMMA scope
  or switch a 3DSS magnifier;
- through parts you fit and remove again. A marked scope, silencer or grenade
  launcher fitted to a gun, a magazine loaded into a gun, an exoskeleton power
  unit, a mag pouch on a suit, a side saddle on a gun, and a backpack deployed
  as a stash all come back marked when you take them off or pick them up.
  Disassembling a gun returns its marked attachments marked. While a part is
  fitted, the gun, suit or stash holding it does not itself count as
  Necessary, nothing on it shows the part's mark, and the part can only be
  unmarked once it is removed;
- into an artefact container: packing a marked artefact, or any artefact into a
  marked container, gives the packed item the mark, and opening it gives each
  its own mark back. A packed item you mark yourself gives its mark to the
  artefact when you open it;
- when you retool a marked magazine: the new magazine is marked.

The mark ends when the item is destroyed, used up or taken apart.

## Requirements

- S.T.A.L.K.E.R. Anomaly 1.5.3.
- GAMMA, modpack definition 920. Built and checked against it; core features
  tested by scripted in-game runs, see Known issues. SortingPlus, with RAX
  Dynamic Custom Functors (puts the menu entries next to Favorite and Junk) and
  RAX Dynamic Icon Layers (draws the tabs), is part of GAMMA.
- Type marks and **Necessary Load** need no Modded Exes feature. Item marks
  need the Modded Exes' server object callbacks, which GAMMA ships. Without
  them Mark Item Necessary is never offered, and the log says
  `[Necessary Items] server object callbacks unavailable: Mark Item is not offered`.
- For Quick Release retention: a magazine mod that provides
  `actor_stash_patch.script`, for example Anomaly Magazines Redux
  ("Mags Redux", by Arti and RavenAscendant), which GAMMA's mod list carries as
  an optional mod that is off by default
  (`207- Mags Redux (Disable G.A.M.M.A. Unjam Reload)`), or GAMMA Mags Reloaded
  (by Priler, released by andtheherois), a separately downloaded fork of Mags
  Redux that is not part of GAMMA. Mags Redux needs GAMMA's
  `G.A.M.M.A. Unjam Reload on the same key`, on by default, switched off, and
  both are full magazine systems that change how weapons are loaded. Without
  one, Quick Release drops marked items like any other item; every other
  protection still works.
- Some kinds of item take an item mark only with the mod that handles them.
  Magazines need Mags Redux or GAMMA Mags Reloaded; mag pouches and side saddles
  come with GAMMA Mags Reloaded; backpacks need one of those two magazine mods.
  If a script that changes a kind of item is missing, or no longer has the
  functions this mod follows, that kind is simply not offered Mark Item
  Necessary.
- Fast Transfer and the Unusable Parts Handler are optional. When either is
  missing, its protection is simply skipped.

## Installation

Install the archive with Mod Organizer 2 and enable it. It overwrites no files;
MO2 priority does not matter. Restart the game after installing or updating.

When it loads, the game log (`xray_<user>.log` in Anomaly's `appdata\logs`
folder) contains one line naming the build:
`[Necessary Items] installed | build=d2026.12.28.1 | section, load and item marks and bulk guards active`.

## Compatibility and conflicts

- **SortingPlus:** SortingPlus's MCM option Block "Move all" for Favorites, on
  by default in GAMMA, keeps Favorites back when you use the Move all button.
  Necessary Items switches that protection off for the moment of each Move all,
  so that Necessary, not Favorite, decides what Move all leaves behind. Your
  SortingPlus setting itself is not changed, Favorite still sorts normally, and
  the setting works again as soon as this mod is removed. The tabs show Favorite
  and Junk whatever SortingPlus's own icon and highlight options are set to; if
  you turn those options on, its icons and highlights appear as well.
- **Fast Transfer, Unusable Parts Handler, companions, Quick Release,
  auto-stacking:** the mod adds a filter in front of each of these, including
  Auto-Stacking Items' `zatura_autostack.stack_item`, and otherwise passes every
  call through unchanged, so it composes with other mods that hook the same
  functions. For a stack with a Necessary Load and excess items, Fast Transfer
  moves only the excess in small timed batches instead of passing the whole
  stack to Fast Transfer's own loop.
- **Inventory screen:** it wraps the inventory screen's Move all button, move,
  move all, drop all and SortingPlus junk-to-trade actions, and the inventory
  lists' stacking check (`UICellContainer:FindSimilar`), which it asks again
  with marked cells hidden, so the other stacking rules still decide. Its script
  name sorts late on purpose, so it wraps the final GAMMA versions of those
  actions.
- **Item marks:** to follow marked items, it also wraps these functions while
  the game runs; each wrapper reads what it needs, then calls the original with
  the same arguments and returns its results unchanged. Anomaly's
  `alife_clone_weapon`, `item_parts.disassembly_weapon`,
  `utils_item.attach_addon` and `detach_addon`, and `item_weapon.attach_scope`,
  `detach_scope` and `toggle_silencer`; G.A.M.M.A. Armors repair like WPO's
  `item_exo_device.install_psu` and `remove_psu`; G.A.M.M.A. Better Quick
  Release System's `item_backpack.actor_on_item_take_from_box`; G.A.M.M.A.
  Artefacts Reinvention's `itms_manager.dropdrop_ArtyContainer` and
  `use_arty_container`; the magazine mods' `magazines.retool_mag_functor` and
  `timer_eject_magazine`; GAMMA Mags Reloaded's `mag_pouches.install_pouch`,
  `remove_pouch`, `speed_loaders.install_loader` and `remove_loader`;
  Interaction Dot Marks' `ui_hud_dotmarks.deploy_backpack` and
  `remove_placed_backpack`; the Quick Action Wheel's `QScopeWheelOption`
  `Attach` and `Detach`; and 3DSS's `magnifier_switch.bind_dummy`. It listens
  to the Modded Exes' server object callbacks and to `actor_on_item_take` and
  `actor_on_before_stash_create`. The pouch, saddle and backpack pick-up
  functions are wrapped as the scripts load, the rest at game start after
  Toggle Scope and the magazine mods have added their own wrappers. When one of
  these mods is missing, only the kinds of item it handles lose Mark Item
  Necessary.
- No known conflicts.

## Options

No MCM options. Marks and Necessary Load targets are set per item type or per
item directly from the inventory context menu.

## Adding or removing mid-save

- **Adding:** safe. Existing saves load with no marked types, Necessary Load
  targets, or marked items; the first save you make afterwards stores the mod's
  marks.
- **Removing:** safe. Type marks (`gamma_necessary_item_sections`), Necessary
  Load targets (`gamma_necessary_item_loads`), and item marks stay in your save
  under the mod's own keys, and a marked magazine keeps one extra entry in its
  magazine mod's record, which the magazine mods ignore. Nothing reads them, so
  they are inert. Items return to normal behaviour immediately, and parts
  removed later come back unmarked.
- **Adding it back after playing without it:** marked types and Necessary Load
  targets return as they were. Item marks are checked when the save loads and
  dropped for items that no longer exist. In rare cases an item of the same
  kind that the game created while the mod was off reuses a destroyed marked
  item's internal number and then shows as marked; unmark it if that happens.

## Uninstall

Disable or remove the mod in MO2. Nothing else needs to be undone: it changes no
settings, and the leftover marks in your saves and magazine records are ignored.

## Known issues

- **Necessary Load** passed scripted in-game checks on `d2026.12.28.1`
  (2026-12-28) over two launches at 1920x1080 on the author's install of GAMMA
  modpack definition 920 (with GAMMA Mags Reloaded and other mods added), the
  second launch loading a disposable save written by the first: 52 of 52 checks
  in launch 1 and all 13 persistence and UI checks in launch 2, with zero mod
  errors in the game log. Covered in game: menu registration right after Mark
  Necessary and Mark Item Necessary; real-GAMMA consumable vs. non-consumable
  eligibility (12 item kinds); opening the context menu and launching the
  16:9 **Necessary Load** popup cleanly over the inventory screen (and closing
  it when inventory closes); carried-count defaults, `items`/`uses`/`rounds`
  hints, 6-digit numeric filtering, `-`/`+` steppers, `Escape` cancel, `Enter`
  accept, `Clear` and `0` removal, `Necessary Load (N)` menu label, and amber
  Necessary tabs; mutual exclusivity with Mark Necessary; excess-only retention
  across the Move all button (single-use food, multi-use cleaning kits, exact
  ammo rounds, and wear-out disassembly tools), stack Move All, stack Drop All,
  Fast Transfer, companion Give All table filtering, and the Quick Release
  condition; single-item Move still allowed on a kept item; and Necessary Load
  targets surviving save and reload.
- Type marks and the original item-mark release passed earlier scripted in-game
  checks on the same install at 1920x1080 over two launches, covering item-mark
  menu entries, single-item cell splits and tabs, unmarking, bulk guards,
  scope/silencer/magazine/PSU/pouch/saddle carry, weapon disassembly, artefact
  containers, backpack stash deploy/pick-up, and save/reload persistence. The
  later fixes (slot 5 silencer toggle, stash/corpse attachment carry and 3DSS
  dummy disassembly, single-item refile preservation, 4:3/container tab layout)
  have been verified by automated tests against GAMMA's scripts rather than a
  live in-game run. In all scripted runs, a script invoked the menu entries and
  actions directly without physical mouse clicks or typed keystrokes.
- Not yet checked in game: physical mouse clicks and keyboard typing inside the
  **Necessary Load** popup; the 4:3 popup layout (`ui_necessary_items_load.xml`)
  and non-16:9 resolutions; the Russian menu and popup text; Quick Release
  itself (only the keep condition was run); the trade screen, sell-offer
  exclusion and automatic junk selling; the Unusable Parts Handler; both kinds
  of auto-stacking; a single-item Drop; taking marked items out of a stash or
  body; the belt; the menu entries in a stash, body or trade list, on the repair
  screen and on a type already marked Necessary; Mark Item on knives,
  binoculars, armour, devices, workshop toolkits and artefact containers; a
  marked container or a packed item marked by hand; the silencer key;
  Interaction Dot Marks' backpack deploy and pick-up; the Quick Action Wheel;
  Toggle Scope; 3DSS dummy scopes and magnifier switches; underbarrel grenade
  launchers; engine scopes such as the PU; a scope's own Use action; level
  changes; a trader restocking; and adding the mod to a save or removing it.
- An NPC who picks a marked item up from the ground ends its mark, except on a
  gun.
- Quest hand-ins and crafting choose items by type, so they can take a marked
  item or spend items counted toward a Necessary Load.
- The Knot turning into Lucifer and the Bat's transmutation produce an unmarked
  artefact.
- Using items up by hand can spend a marked item, for example as melter fuel,
  for the Lucifer sacrifice or as a repair-support item.
- A Fast Transfer of a stack that somehow contains a marked item moves that
  item too. A marked item normally never joins a stack.
- Nothing shows the mark of a part fitted to a gun, suit or stash; remove the
  part to see or change it.
- A magazine offers Mark Item Necessary only once the magazine mod has set it
  up, a moment after it appears.
- Without RAX Dynamic Icon Layers the tabs are not drawn, and the log says so.
  The marks and every protection still work.
- Without SortingPlus, tabs show only Necessary.
- On cells a trader refuses, the red tint also colours the tab, so Junk,
  Necessary and Junk + Necessary look alike there.
- On screens wider than about 22:9, such as 32:9, the stack count can still
  cover part of the tab on stacked items one cell wide.
- Some optional performance mods (such as development builds of Anti Lag)
  disable the Modded Exes' server object register callback. When those
  callbacks are unavailable, **Mark Item Necessary** is automatically turned off
  while type marks and **Necessary Load** continue to work normally.
- Without Mags Redux or GAMMA Mags Reloaded enabled (GAMMA's default has
  neither), Quick Release does not keep marked items, and backpacks are not
  offered Mark Item Necessary.
- While this mod is enabled, SortingPlus's MCM option Block "Move all" for
  Favorites (on by default in GAMMA) has no effect, so the Move all button moves
  Favorite types; mark those types Necessary (or set a Necessary Load) instead.

## Changelog

### d2026.12.28.1

- Added **Necessary Load** for all consumables (food, drinks, mutant food and
  parts, medicine and drugs, repair and cleaning kits, crafting/repair parts
  and materials, single-use upgrade kits, wear-out disassembly tools,
  ammunition, grenades, mines and IEDs, fuel, matches, multi-use stoves,
  batteries and glowsticks), replacing **Mark Item Necessary** wherever it
  previously applied to consumables (such as wear-out disassembly tools; any
  existing item mark on one from an earlier save can still be unmarked).
- Clicking **Necessary Load** opens a modal popup (with 4:3 and 16:9 XML
  layouts and English/Russian localization) to designate the exact number of
  items, remaining uses, or rounds to keep, with `-`/`+` steppers (Shift for
  +/-10), live numeric filtering, Enter/Escape shortcuts, and Set/Clear/Cancel.
- Added exact-unit keep-set selection and excess-only bulk handling across Move
  all, stack Move All (including Hideout Furniture and trade sell-offer
  exclusion), stack Drop All, Fast Transfer (batched excess transfer on mixed
  stacks), SortingPlus automatic junk selling, companion Give All and weight
  checks, Quick Release, Unusable Parts Handler, and Anti Lag auto-stacking.
- Made **Necessary Load** and **Mark Necessary** mutually exclusive while
  keeping both clickable on consumables and sharing the Necessary tab (with the
  designated count shown on the context-menu entry).
- Persisted Necessary Load targets per save under `gamma_necessary_item_loads`.
- The install log line now ends
  `section, load and item marks and bulk guards active`.

### d2026.12.8.2

- Deferred deadline pruning in `settle_registered_returns` until after all
  queued stash/corpse returns in the same tick are matched, preventing a tick
  boundary from dropping concurrent marked attachments.
- Preserved item marks when disassembling a weapon inside a stash or corpse
  whose marked 3DSS scope is toggled off and spawns its `_off` dummy (which
  3DSS replaces onto the actor), without relaxing ownership checks for ordinary
  stash parts.
- Updated `Known issues` so it distinguishes earlier in-game scripted checks
  from the newer automated-test-verified fixes.

### d2026.12.8.1

- Toggle Silencer hotkey carry now also scans pistols equipped in slot 5 (the
  binocular slot used by GAMMA's Knife Pistol in Binocular Slot).
- Detaching engine attachments or disassembling a weapon directly inside a stash
  or corpse (`npc_bag`) now preserves parked item marks for the returned parts
  and no longer lets an unrelated actor pickup consume a container's pending
  return.
- Marking or unmarking a single unstacked item no longer refiles it to the
  bottom of the bag when it neither splits from nor merges into another stack.
- Adjusted stack-counter tab clearance for 4:3 displays and stopped shifting
  tabs downward on non-degradable empty artefact containers.

### d2026.11.13.1

- Fixed the Russian menu entries, which showed garbled text in game. The
  Russian string file is now plain windows-1251 text, like GAMMA's own.

### d2026.11.12.1

- New **Mark Item Necessary** and **Unmark Item Necessary** entries mark one
  item instead of its whole type. The marked item gets a cell of its own with
  the Necessary tab and is kept back by the same bulk and automatic actions as
  a marked type, while identical unmarked items move as usual.
- An item mark follows its item through saves, level changes, stashes and
  traders, gun rebuilds, parts fitted and removed again (weapon attachments,
  magazines, exoskeleton power units, mag pouches, side saddles), packed
  artefacts and deployed backpacks.
- A stack's move all and drop all keep back a marked item that sits inside the
  stack. GAMMA's Auto-Stacking Items leaves a kind alone while you carry a
  partly used item of it marked with Mark Item Necessary.
- Item marks need the Modded Exes' server object callbacks, which GAMMA ships.
  Type marks still need none.
- Each integration now installs on its own: one that fails is logged once and
  costs only itself.
- The install log line now ends `section and item marks and bulk guards active`.

### d2026.11.9.2

- First public release.

## Credits

Necessary Items copies no code or assets from other mods. It integrates with
them through their public functions, and thanks their authors:

- RavenAscendant: SortingPlus, RAX Dynamic Custom Functors, RAX Dynamic Icon
  Layers and the stacking control the magazine mods carry.
- Ishmaeel (Ishy): Fast Transfer.
- G_FLAT: Unusable Parts Handler.
- Arti and RavenAscendant: Anomaly Magazines Redux (Mags Redux), whose
  `actor_stash_patch.script` Quick Release hook this mod adds its condition to,
  and whose magazine records carry item marks.
- Priler and andtheherois: GAMMA Mags Reloaded, which carries the same hook and
  the mag pouches and side saddles that item marks follow.
- demonized: the Modded Exes, whose server object callbacks item marks rely on.
- Arti, Momopate and Fermuto: Weapon Parts Overhaul, Barrel Condition Effects
  Display and Part Disassembly Fix, which make up the weapon disassembly the
  mod follows.
- Catspaw: Interaction Dot Marks.
- HarukaSai: Quick Action Wheel.
- Redotix99, andtheherois and party50: 3DSS for GAMMA.
- Zatura: Auto-Stacking Items, and Jack Harris, whose Anti Lag carries an
  improved copy of it.
- The GAMMA team: GAMMA, the Better Quick Release System, the GAMMA Fast
  Transfer fix, Artefacts Reinvention and Armors repair like WPO.

## Licence

The mod's own code is licensed under CC BY-NC-SA 4.0. See `Necessary Items - LICENSE.txt`.
