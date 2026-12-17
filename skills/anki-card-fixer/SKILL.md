---
name: anki-card-fixer
description: "Fixes the Anki cards the user has flagged while reviewing. Red flag means follow the note written on the card, green means add a picture, orange means add a pronunciation, and fixed cards turn purple. Works live through the AnkiConnect add-on when Claude can reach the user's computer (Claude Code or an Anki connector), or through an export and re-import file anywhere else (claude.ai, desktop, phone). Use when the user asks to fix, clean up or process flagged cards, add pictures or pronunciations to cards, or act on notes they wrote on the backs of cards."
license: MIT
---

# Anki Card Fixer

The user flags cards during reviews to say what needs doing, then hands the whole batch to Claude. This skill finds those cards, does the one thing each flag asks, and marks the card fixed. It never makes new cards; new cards come from the `anki-deck-builder` skill.

## Flag convention (default)

| Flag | Search | Meaning | What to do |
|---|---|---|---|
| Red | `flag:1` | The user wrote an instruction on the card (in any field, often the back), such as "make this shorter" or "this answer is wrong". | The written note is the source of truth. Do exactly what it says. |
| Orange | `flag:2` | Add a pronunciation. | Add a respelling in the same field as the term, for example `Inculcate<br><i>(in-KUL-kayt)</i>`. Only for genuinely hard-to-pronounce terms. |
| Green | `flag:3` | Add a picture. | Follow "Adding a picture" below. |
| Purple | `flag:7` | Already fixed by Claude. | Skip. |

If the user says they use different colors, follow theirs for the rest of the conversation. Search `-flag:0 -flag:7` to get every card that needs attention. Blue, pink and turquoise flags mean nothing by default: leave those cards alone and mention them in the summary.

**First run:** if the user hasn't used this skill before, show them the table above in two lines and tell them how to flag in Anki (Ctrl+1 to Ctrl+7 on Windows and Linux, Cmd+1 to Cmd+7 on Mac, or the flag icon on mobile), and how to leave a note for a red card (edit the card and type the instruction at the end of the Back field).

## Reaching Anki: pick the route

Use the first route that works, and tell the user in one line which one you're using.

### Route A: live, through AnkiConnect

Works when you can run shell commands on the user's own computer (Claude Code, or a desktop setup with a local shell) and the free AnkiConnect add-on (code 2055492159) is installed with Anki open. It listens on `http://localhost:8765`:

```bash
curl -s -m 30 localhost:8765 -X POST -d '{"action":"findCards","version":6,"params":{"query":"-flag:0 -flag:7"}}'
```

For longer work, write a short Python script that posts to the same address. Useful actions: `findCards`, `cardsInfo`, `notesInfo`, `updateNoteFields`, `addTags`, `storeMediaFile`, and `setSpecificValueOfCard` with `keys:["flags"]` to change a flag (purple is `newValues:[7]`). `updateNoteFields` silently does nothing on a note that is open in Anki's Browse window, so if a field didn't change, ask the user to close Browse and retry.

If AnkiConnect doesn't answer, ask the user to open Anki (or open it yourself if you have a tool for that) and retry once. If the add-on isn't installed, give the one-line install: Tools > Add-ons > Get Add-ons, code `2055492159`, then restart Anki.

### Route B: an Anki connector

If an Anki MCP connector is connected, use its tools for the same steps.

### Route C: export, fix, re-import (works everywhere)

In claude.ai, Claude Desktop without a shell, or the phone app, you can't reach the user's computer. Have them export the flagged cards and import your fixed file back. Anki matches notes by their GUID, so the import updates the existing cards in place and keeps their review history.

1. Ask the user to do this in Anki desktop (it takes about a minute):
   - Open **Browse**, type `-flag:0 -flag:7` in the search bar, press Enter.
   - Select all (Ctrl+A or Cmd+A), then **Notes > Export Notes**.
   - Format: **Notes in Plain Text (.txt)**. Tick **Include unique identifier**, **Include notetype name**, **Include deck name** and **Include tags**. Untick HTML stripping if offered (keep HTML).
   - Send the .txt file here.
2. Read the file. The header lines starting with `#` say which column holds what (`#guid column`, `#notetype column`, `#deck column`, `#tags column`). Plain-text exports don't carry flags, so each red-flag note shows up only through the instruction written in it; treat any note with a written instruction as red. For a note with no instruction, ask the user which flag it had, or treat it as green if it has an "(add a picture)" placeholder.
3. Fix each note (workflow below). Keep the GUID, note type and deck columns exactly as they were. In the tags column, keep every existing tag and add `claude-fixed` (the import replaces the tag list, so a dropped tag is lost).
4. Write a new .txt with the same header lines and only the notes you changed. Pictures can't ride inside a .txt file, so for green cards either add the image as an `<img src="name.png">` tag and hand the user the image files to drop into Anki's media folder (Tools > Check Media > open the folder), or use Route A next time. Say which.
5. Tell the user: **File > Import**, pick the file, set **Existing notes** to **Update**, and import. Then in Browse search `tag:claude-fixed` and set those cards to purple (select all, then Ctrl+7 or Cmd+7) so they don't come back next time.

## Per-card workflow

1. Read the card (fields, note type, tags).
2. Do what the flag asks (table above). For a red card, address exactly the written instruction.
3. If a red card has no instruction, look only for real defects: a missing or broken image, confusing or ungrammatical wording, stray HTML, broken cloze syntax, a back that doesn't answer the front, a duplicate. A hard card is not a defect.
4. Fix it. Rewrite awkward phrasing to be clear and short, fix cloze or HTML errors, improve visual clarity if that was the request. Cards follow the same quality rules as the deck builder: one idea, one readable sentence, the back answers exactly the front.
5. If you changed the card: remove the instruction note or "(add a picture)" placeholder you addressed, and mark it purple (Route A) or tag it `claude-fixed` (Route C).
6. If you made no change, leave the card exactly as it is, flag and note included. Never mark a card fixed unless it actually changed for the better.
7. Be conservative. If you aren't confident about the right fix, leave it and say why in the summary.

## Adding a picture (green flag)

Aim for the best picture, cheapest source first:

1. **The source the card came from.** If the user still has the lecture slides or PDF, ask for it and crop the matching figure to the relevant panel.
2. **A real image from the web:** Wikimedia Commons, open textbooks, openly licensed photos and micrographs.
3. **Draw it locally** when the card wants a graph, curve, chemical structure or simple schematic (matplotlib, RDKit or SVG).
4. **A generated image** only if the user has an image tool connected and wants it. Never generate graphs, math or chemical structures, and never put text in a generation prompt.

Rules that keep pictures useful:
- One clear subject, high contrast, nothing busy. Labels only when naming parts is the point of the card, and then large enough to read on a phone.
- Images must not dwarf the text. Crop blank margins, resize to about 800 pixels wide, and display with `style="max-width:100%;max-height:300px;"`.
- Pictures usually go on the back, but follow the card's own layout.
- Always look at an image before attaching it. Reject wrong anatomy, garbled text or anything misleading. Generated images are not verified photographs, so never use one on a card that tests fine detail.
- With Route A, store the file with `storeMediaFile` and insert `<img src="filename">` into the field.

## Asking questions

Ask only when you really need to. In a live conversation, ask. In a scheduled or unattended run, don't ask; make the most likely choice and state it in the summary.

## Finishing a run

Give a short summary: how many flagged cards you found, how many you changed, and for each changed card what changed and which instruction it addressed. List cards left alone and why, and any unusual flag colors you saw. For Route C, end with the three import steps again.
