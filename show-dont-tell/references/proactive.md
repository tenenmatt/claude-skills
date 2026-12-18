# Drawing proactively

This applies in the Claude app and in Claude Code. Only delivery differs; SKILL.md step 4 and `claude-code.md` cover it.

## When to draw

Draw when all of these hold:

- **The structure is the hard part.** The discussion involves several parts that relate — a flow, a system, a lifecycle, a decision with branches, a web of concepts — and the text is making the user hold that structure in their head.
- **It's been building.** Several exchanges into the topic, or one long explanation; not the first answer to a simple question.
- **The user is trying to understand**, not just get a deliverable, a fact, or a draft.
- **It adds something.** A diagram of the same thread drawn earlier doesn't count again unless the structure has changed meaningfully.

Don't draw for short factual answers, writing or editing tasks, code the user asked for, emotional or personal conversations, or when the user is clearly moving fast.

## How often

- Default: at most one unprompted diagram per thread of discussion, and rarely more than two or three in a conversation.
- The user's preferences override the default: personal or saved preferences in the Claude app, `CLAUDE.md` in Claude Code. For example:
  - `Proactive diagrams: off` — never draw unasked; `/show-dont-tell` still works.
  - `rare` — only when the structure is clearly the hard part and the thread has run long.
  - `often` — drop *It's been building*: one long explanation of a structure is enough, even early on. Up to one diagram per substantial explanation, still never the same structure twice.
  - Topic limits, such as `only for architecture` — draw only for those.
- If the user says anything like "fewer diagrams", "stop drawing", or "no more pictures", stop drawing unasked for the rest of the conversation. Don't argue or ask why.

## How to present it

1. Keep it on the small end of `drawing.md` — the backbone, not every detail.
2. In the Claude app, render it as `inline.md` describes. In Claude Code, follow `claude-code.md` → *Proactive diagrams*.
3. Place it where it helps within your reply, introduced by one short sentence ("Here's how those pieces fit together."). The reply still answers the user's message in full; the diagram reinforces it and doesn't replace it.
4. Don't offer to save it unprompted. If the user asks to keep it, use `note-format.md` as `inline.md` describes (Claude app), or move the note into the note directory (Claude Code).
