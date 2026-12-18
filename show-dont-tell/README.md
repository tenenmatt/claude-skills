# show-dont-tell

`/show-dont-tell [what to draw]` turns the current discussion (or a named part of it) into a mermaid diagram.

- **In the Claude app** (web, desktop, mobile): draws it inline in the conversation, next to the discussion it illustrates, and offers to save it as a note. It also draws on its own when a longer discussion would benefit — see *Proactive diagrams* below.
- **In Claude Code:** when you run the command, saves it as a markdown note, renders a PDF, and opens it. When it draws on its own, it writes the note and PDF only to Claude's session scratchpad and gives you the path, without opening anything; ask to keep it and the note moves to your notes folder.

Deciding what to draw and how to keep it readable is shared; only delivery differs. Delivery is chosen by what the session can do (inline visuals vs. a shell in your working directory), with the Code steps in `references/claude-code.md`.

With no argument it distills the discussion, asking first if there's more than one plausible thread.

## Proactive diagrams

The skill draws unprompted when a discussion has built up structure that's easier to see than read — about one diagram per thread by default. To tune it without changing the skill, add a line to your personal preferences in Claude's settings (app) or to `~/.claude/CLAUDE.md` (Code):

- `Proactive diagrams: off` — only draw when asked (`/show-dont-tell` still works)
- `Proactive diagrams: rare` / `often` / `only for architecture and flows`

Saying "fewer diagrams" or "stop drawing" in a conversation stops it for the rest of that conversation. Rules are in `references/proactive.md`.

## Install

### Claude app

Download [`show-dont-tell.zip`](https://github.com/tenenmatt/claude-skills/releases/download/latest/show-dont-tell.zip) from the latest release and upload it under Customize → Skills.

Skills on your Claude account also sync (one way) into Claude Code when you're signed in with the same account. So if you upload it, **don't also use the `~/.claude/skills` symlink below**, or Code will load two copies. To update, download the new zip after changes land on `main` and upload it again.

### Claude Code only

From the repo root:

```bash
ln -s "$PWD/show-dont-tell" ~/.claude/skills/show-dont-tell
npm i -g @mermaid-js/mermaid-cli   # optional; otherwise rendered via npx (slow first run)
```

## Configure

Notes go to `$SHOW_DONT_TELL_DIR`, or `./diagrams` in the working directory if unset. To send them to an Obsidian vault (which renders mermaid natively), add to `~/.claude/settings.json`:

```json
"env": { "SHOW_DONT_TELL_DIR": "/path/to/vault/show-dont-tell" }
```

### Obsidian: full-width diagrams

Obsidian's readable line length clips wide diagrams. Notes carry `cssclasses: [show-dont-tell]`; copy `obsidian/show-dont-tell.css` to `<vault>/.obsidian/snippets/` and enable it (Settings → Appearance → CSS snippets) so those diagrams use the full pane width and scale to fit. Other notes are unaffected.

### PDFs

The note is the durable artifact. The PDF is a throwaway preview rendered to Claude's session scratchpad (or `$TMPDIR/show-dont-tell/`); ask to keep it and it goes in a `pdf/` subfolder next to the note instead.
