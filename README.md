# Taste & Tell! — Christmas Brick Draw

A Christmas and toy-brick themed participant picker for a five-round tasting game. The interface is in English and works entirely in the browser.

## Run

Download this repository and open `index.html` in a modern browser. No installation, build step, or internet connection is required after downloading.

To publish with GitHub Pages, open **Settings → Pages**, choose **Deploy from a branch**, and select **main / (root)**.

## Host the game

1. Click **Names** in the bottom-right corner.
2. Paste the full participant list, one name per line, then click **SAVE LIST**. Individual names can also be added.
3. Click **NEW SESSION** before the actual event to clear rehearsal results while keeping the roster.
4. Close the editor, select **THE TASTER** or **THE GUESSER**, and click the yellow draw button.
5. After both roles have been drawn, click **NEXT ROUND**. Five rounds use ten different people.

The two modes share a selection history. Selected people are removed from both pools. Roster edits do not clear previous results. Undo, reset, and CSV export are available in the Names panel.

## Presentation controls

- **F**: full screen
- **Space**: draw or advance to the next round
- **1 / 2**: choose Taster / Guesser
- **Esc**: close the Names panel
- Sound can be toggled in the top-right corner.

## Storage

The roster and draw progress are stored in this browser's local storage. A different browser, device, URL, or cleared browser storage starts separately. Use the same browser tab throughout the event.

This is a static client-side application. Its source code, bundled initial roster, and selection logic can be read by anyone with access to the repository or webpage source. The Names panel is a presentation convenience, not authentication.


## Replace an absent participant

Open **Names** and use **REDRAW TASTER** or **REDRAW GUESSER** under **Someone absent? Redraw this round.** Confirm the absent person's name. The page closes the panel and rolls a replacement for that role in the same round.

- The other role is kept, even if both roles had already been selected.
- Absent people are excluded from both modes for the rest of this session.
- Replacement draws do not reapply a first-draw preset.
- You may redraw again if the replacement is also absent, including in round five.
- **UNDO LAST DRAW** can undo a replacement and restore the preceding person.
- **NEW SESSION** clears both results and absence records.
- A replacement requires another eligible person in the pool.

Absences and replacements are saved locally together with the draw progress. Only the final participant for each role appears in the exported results.
