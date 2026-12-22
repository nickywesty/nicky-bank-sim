# nickyBankOrganizer bank sim

See your OSRS bank tab by tab, arrange it by dragging, and let nickyBankOrganizer put your real bank in that order.

**Open it:** https://nickywesty.github.io/nicky-bank-sim/

## Steps

1. **Step 1, in the script:** under **Steps**, turn on **Copy my bank** and run the script once with a bank in reach.
   It reads your bank, fills the **Bank code** box and stops without moving anything.
2. **Step 2, in the sim:** copy the whole **Bank code**, paste it into **Bank code from the script** and press **Load**.
   - Drag an item onto another and the two swap places; nothing else moves. Click picks one, Ctrl+click picks more,
     Shift+click picks a run; dragging a picked item swaps all of them with the items from there on. The Insert
     button above the bank works like the game's Insert mode instead: the item goes in between. Drop on a tab
     button, or on the empty space after a tab's last item, to put items at the end of that tab, or on the box at the
     bottom to make a new tab.
   - **Ready-made layouts** are made by the script from your own bank. Main / PvM comes three ways (all gear in one
     tab; a tab per combat style; supplies first), Ironman three ways (all gear in one tab; a tab per combat style; a
     tab per skill), each Ironman one with an Alch tab of the junk, plus Skiller and Simple (4 tabs).
     **Use it** lays out the whole bank, and **⇅** on a tab orders just that tab like the picked layout.
   - **Copy another player's layout** (experimental: check the result before you copy the code; the ready-made
     layouts are the safe choice) from RuneLite's [Bank Templates](https://runelite.net/plugin-hub/show/bank-templates)
     plugin (by Spryt): in its side panel open **Browse**, import a layout, right-click it under **My templates**, press
     **Copy as JSON**, paste it under **Copy a layout from Bank Templates** and press **Use template**. Your items go in
     the spots the layout gives them (another version of an item counts: a recolour, a charge, a dose), and what the
     layout doesn't have goes to the tab with items like it, or else stays in its own tab (a layout of only a main tab,
     like a pet collection, becomes tab 1 and your tabs move along one). Pasted with no bank loaded, it shows as
     placeholders.
   - **Line up sets**: ⊞ on a tab (or Every tab) puts full sets side by side, one set a column: helms, bodies, legs,
     shields, gloves and boots each in their own row. The bank has no gaps, so the tab's other items fill the empty
     cells; a tab with too few of them says how many it needs.
   - **Boss tab**: pick a boss (Vorkath, Zulrah, Barrows, Nex, Corrupted Gauntlet, the three raids, the four God Wars generals, or Cerberus, Alchemical Hydra, Abyssal Sire, Kraken, Grotesque Guardians and Thermonuclear smoke devil) and a tab. It gathers
     what you own for that boss from every tab: the gear from the OSRS Wiki strategy page (best first, slot by slot),
     the supplies and the drops.
   - **Find an item** also moves everything it finds to a tab you pick (e.g. `*potion(4)` into a new tab).
   - Tick **Add what I don't have as placeholders** on a boss tab to plan it: each gear, supply or drop line you own
     nothing of gets its best item as a placeholder.
   - Each tab's buttons: **gp** sorts by GE price (dearest first, prices from the OSRS Wiki), **⚗** puts every dose or
     charge of an item together (4 to 1), **◌** turns the tab into placeholders as a plan (press again to undo it),
     **⊞** lines up sets, **⇅** orders it like the picked ready-made layout, **A-Z** by name.
   - Gear you don't have yet: search for it under **Find an item** and drag it in as a placeholder (faded). It keeps
     its spot for when you get it. Pick placeholders and press Delete to take them out.
   - **Undo** (Ctrl+Z) goes back a step. Nothing is saved: closing or reloading the page clears it, so copy the code before you leave.
3. **Step 3, in the script:** press **Copy code** in the sim, paste it into **Paste a code** (under Steps), turn on
   **Sort the bank** and run.

Notes: in game a placeholder becomes a bank filler (script setting **Bank fillers for missing items**), so the rows
line up like the sim; once you own the item, run again and it takes the filler's spot. A filler takes a bank space:
add only as many as the script's finish message asks for and clear the spare ones it names. Without fillers, or with
the setting off, the bank closes up around what you have. Placeholders after a tab's last item get no filler. The
script leaves the main tab's order as it is. Items you get later go after the listed ones, in the tab with the most of
their kind.

Nothing you paste is saved or sent anywhere: the page has no server and keeps nothing in your browser. Item names come from the RuneLite item cache (static.runelite.net) as one list for every item, and each icon is loaded from there by its item id. Prices (only when you press gp) are the OSRS Wiki's full price list, the same for everyone. Item versions (only when you use a template) come from RuneLite's list on GitHub, also one list for every item.
