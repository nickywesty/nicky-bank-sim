# nickyBankOrganizer bank sim

See your OSRS bank tab by tab, arrange it by dragging, and let nickyBankOrganizer put your real bank in that order.

**Open it:** https://nickywesty.github.io/nicky-bank-sim/

## Steps

1. **Step 1, in the script:** under **Steps**, turn on **Copy my bank** and run the script once with a bank in reach.
   It reads your bank, fills the **Bank code** box and stops without moving anything.
2. **Step 2, in the sim:** copy the whole **Bank code**, paste it into **Bank code from the script** and press **Load**.
   - Drag items where you want them. Click picks one, Ctrl+click picks more, Shift+click picks a run; dragging a
     picked item moves all of them. Drop on a tab button to put items at the end of that tab, or on the box at the
     bottom to make a new tab.
   - **Ready-made layouts** (Main / PvM, Ironman, Skiller, Simple) are made by the script from your own bank:
     **Use it** lays out the whole bank, and **⇅** on a tab orders just that tab like the picked layout.
   - Gear you don't have yet: search for it under **Find an item** and drag it in as a placeholder (faded). It keeps
     its spot for when you get it. Pick placeholders and press Delete to take them out.
   - **Undo** (Ctrl+Z) goes back a step. Nothing is saved: closing or reloading the page clears it, so copy the code before you leave.
3. **Step 3, in the script:** press **Copy code** in the sim, paste it into **Paste a code** (under Steps), turn on
   **Sort the bank** and run.

Notes: the bank has no gaps in game, so items close up and a placeholder takes no slot until you own the item. The
script leaves the main tab's order as it is. Items you get later go after the listed ones, in the tab with the most of
their kind.

Nothing you paste is saved or sent anywhere: the page has no server and keeps nothing in your browser. Item names come from the RuneLite item cache (static.runelite.net) as one list for every item, and each icon is loaded from there by its item id.
