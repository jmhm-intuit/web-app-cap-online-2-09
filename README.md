# Captain Match Planner v2.9 Local Prototype

A local, mobile-first 7v7 soccer match planner for tournament-based teams.

## Run locally

Double-click `index.html`, or run:

```bash
cd captain-match-planner-v2_8-local
python3 -m http.server 5174
```

Then open:

```text
http://localhost:5174
```

If the port is busy, use another one, for example `5175`.

## What's new in v2.9

- Added a new selectable player avatar as **Avatar 19**.

## What's new in v2.7

- The visible app title is now **Captain Match Planner** instead of SquadFlow Captain.
- Home shows a small explicit app version label.
- The lineup and share-card pitch were lightened and re-anchored so players stay inside the field.
- 7v7 formation slots were adjusted:
  - 2-3-1 uses FWD, LM, CM, RM, LB, RB, GK.
  - 3-2-1 uses FWD, LM, RM, LB, CB, RB, GK.
- AM was removed from the 3-2-1 formation.
- Existing 3-2-1 lineups are migrated from CM/AM into LM/RM.
- Tournament schedule logic now uses skip dates explicitly, so skip weeks stay grey and do not get refilled by accident.
- Tournament match labels and numbering are scoped per tournament and recalculate after schedule edits.
- Auto-generated blank extra matches can be trimmed back to the tournament target, preventing inflated “matches left” counts.
- Home calls out the active tournament name alongside the remaining match count.

## Previous v2.6 refinements

- Auto-suggest modes were renamed to Positional and Sign-up order.
- Sign-up order now prioritizes the WhatsApp/import order while still protecting role fit and the goalkeeper slot.
- Support players have stronger visual contrast in the Team view.
- Goalkeepers can be selected as Player Out, appear last in the list, and show a GK note.
- GK substitutions require the incoming player to be GK-capable.
- Substitution position overrides are available by double-clicking the position chip. The incoming player takes the selected position, and the player currently there shifts into the outgoing player’s old position.

## Notes

Data is stored in browser `localStorage`. Use Export/Import to back up data.

If old local data creates visual issues, use Reset or import a clean backup.


## v2.9 update
- Replaced Avatar 19 with the final Joey avatar.
- Formation-by-moment now uses compact read-only markers instead of editable cards.
- Field player cards and markers scale from the pitch size so smaller screens do not cause overlap.
- Adjusted 7v7 slot coordinates to keep GK and defensive labels inside the field.
