# Anki card fixer (a Claude skill)

You flag cards in Anki while you review. This skill takes the flagged cards and does the one thing each flag asks for. It never makes new cards.

| Flag | Meaning | What Claude does |
|---|---|---|
| Red | You wrote an instruction on the card ("make this shorter", "this answer is wrong") | Follows your note. If there is no note, it only looks for real defects (broken image, confusing wording, stray HTML, broken cloze, a back that doesn't answer the front, a duplicate) |
| Orange | Add a pronunciation | Adds a respelling next to a hard-to-say term |
| Green | Add a picture | Finds or draws a picture and adds it to the card |
| Purple | Already fixed | Skipped |

Other flag colors are left alone and mentioned in the summary. If you use different colors, tell Claude and it follows yours. Fixed cards turn purple, or get a `claude-fixed` tag if you work through an export. If Claude is not confident about a fix, it leaves the card as it is and says why.

## Where it works

The skill picks the first route that works and tells you which one it is using.

- **Live, through AnkiConnect.** For Claude Code, or any setup where Claude can run commands on your computer. Needs the free AnkiConnect add-on (Tools > Add-ons > Get Add-ons, code `2055492159`) and Anki open.
- **An Anki connector.** If you have an Anki MCP connector attached to Claude, it uses that.
- **Export, fix, re-import.** Works anywhere, including claude.ai, Claude Desktop and the phone app. You export the flagged notes from Anki as a plain text file, send it to Claude, and import the fixed file back. Anki matches notes by their unique ID, so the import updates your existing cards and keeps your review history.

## Install

**Claude Code**

```bash
git clone https://github.com/ynpwznn5jp-hue/anki-card-fixer.git
mkdir -p ~/.claude/skills
cp -r anki-card-fixer/skills/anki-card-fixer ~/.claude/skills/
```

Then start a new session so the skill loads.

**claude.ai or the Claude desktop app**

1. Turn on Code execution and file creation (Settings > Capabilities).
2. Zip the skill folder so the zip contains the `anki-card-fixer` folder:
   ```bash
   cd anki-card-fixer/skills && zip -r anki-card-fixer.zip anki-card-fixer
   ```
3. Open Customize (or Plugins) > Skills > Upload a skill, and upload `anki-card-fixer.zip`. Make sure its toggle is on.

## Use it

Flag cards while you review (Cmd+1 to Cmd+7 on Mac, Ctrl+1 to Ctrl+7 on Windows and Linux, or the flag icon on mobile). For a red card, type your instruction at the end of the Back field. Then ask Claude something like:

- "Fix my flagged Anki cards"
- "Add pictures to my green cards"
- "Process the notes I wrote on the backs of my cards"

## Notes

- Always read the changes before you rely on them. The skill is conservative, but it is an AI rewriting your cards.
- Green-flag pictures: if you use the export route, pictures can't ride inside a text file, so Claude gives you the image files to drop into Anki's media folder.
- Anki is used here only to describe file compatibility. Not affiliated with or endorsed by Anthropic or the Anki project.

## The paid pack

This is the free sample from Study Stack, five study skills for Claude for $24 one time: https://payhip.com/b/0ZEiu. This skill stands alone and you do not need the pack. (The skill mentions `anki-deck-builder` for making new cards. That one is in the paid pack and is not included here.)

Free sample page: https://payhip.com/b/TLyOv

## License

MIT, see `LICENSE`. This covers this repo only. The paid pack is sold under its own personal-use license.
