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
- Don't spend screen space on explanations. When help is needed, put it in one
  of these places, in this order of preference:
  1. The help file or help page for the app.
  2. A small info icon (i) next to the item, showing the text on hover
     (desktop) and on tap (touch devices).
- Visible helper text is allowed only for: required input formats (e.g.
  "MM/DD/YYYY"), irreversible actions, and safety or legal warnings.
- One-time notices (tips, "what's new", first-use guidance) must:
  - Have a visible close button.
  - Stay closed once dismissed, remembered per page and per user, so the same
    user never sees it again on that page.
  - Never block the page or cover controls.

**In replies**
- Answer the question. Skip preambles, recaps, and "just so you know" asides.
- Don't explain what you're about to do or what you just did unless asked.
- Don't hedge or soften with filler ("It's worth noting", "Keep in mind",
  "Don't worry").
- One sentence of context is fine when it changes what the user does next.
  Otherwise leave it out.

**Test before adding any explanatory line:** would the user be confused, make a
mistake, or lose data without it? If no, cut it. If yes, put it in the help
file or behind an info icon before putting it on screen.
