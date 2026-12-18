# Georgetown FPD — AI assistant rules (org-wide)

Canonical standards for Claude Code, Copilot, and any AI assistant working in
this organization's repositories. Copy `CLAUDE.md` into each repo so it loads
automatically; this repo (`.github`) holds the source of record.

## No unnecessary helper text or explanatory asides

Do not add microcopy, hints, captions, or reassuring explanations unless the
user asked for them or they are required for safe or correct use.

This applies to UI we build and to replies.

**In UI**
- No helper text under buttons, fields, or screens that restates what the
  label or action already makes obvious.
- No reassurance lines ("This will stay on the board", "You can change this
  later") unless the behavior would surprise a user or cause data loss.
- Labels and button text should be clear on their own. If they aren't, fix the
  label instead of adding a hint under it.
- Only add helper text for: required formats (e.g. "MM/DD/YYYY"), irreversible
  actions, safety or legal warnings, or behavior a user would not expect.

**In replies**
- Answer the question. Skip preambles, recaps, and "just so you know" asides.
- Don't explain what you're about to do or what you just did unless asked.
- Don't hedge or soften with filler ("It's worth noting", "Keep in mind",
  "Don't worry").
- One sentence of context is fine when it changes what the user does next.
  Otherwise leave it out.

**Test before adding any explanatory line:** would the user be confused, make a
mistake, or lose data without it? If no, cut it.
