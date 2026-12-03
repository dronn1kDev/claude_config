---
name: analyze
description: Run a structured analysis or research of a question — settle its width (which paths/angles to investigate, 1–3 by default) and depth (quick / standard / deep), launch one `dk-research:analyst` subagent per path in parallel, then merge their findings into one answer with confidence levels and sources. Use this whenever the user asks to analyze, research, investigate, study, or compare something — "analyze", "research", "investigate", "study the question", "figure out which is better" — even if they don't mention width or depth. Not for static code analysis tools (flutter/dart analyze, linters) or for reviewing a diff.
---

# Analyze

The user wants answers they can act on, and two things decide the shape of the work:
**width** — which paths the research goes down — and **depth** — how long it takes and how
well-verified the result is. The user picks the width; depth defaults to standard. Everything
else here is about running the paths in parallel and merging them honestly.

## 0. Language

Talk to the user in the language they chose for this kit:

1. Read `~/.config/dronn1k-kit/language` (`cat ~/.config/dronn1k-kit/language 2>/dev/null`).
   Its single line is the language name in English, e.g. `Russian` or `English`.
2. If the file is missing or empty, or the user asks to change the language (in whatever
   language they ask), ask with AskUserQuestion, phrased in the language of the user's
   message: which language to talk in. Options: Russian, English, and the language of this
   message, each named in the language of the user's message; AskUserQuestion's own "Other"
   lets the user type any language. Resolve the answer to a language name in English, then
   `mkdir -p ~/.config/dronn1k-kit` and write that name to `~/.config/dronn1k-kit/language`,
   replacing what was there.
3. Use that language for everything you say to the user here: questions, announcements, the
   headings and labels of the answer. Templates below show English headings and labels —
   translate them into the chosen language, keeping the structure.

## 1. Read the request

Pull out of the user's message:

- **Question** — what they want to know.
- **Goal** — what decision or understanding the answer is for. Often implied; if it is
  genuinely unclear and would change what counts as important, ask (step 2).
- **Width** — paths the user named explicitly ("look at it from the price and support angles",
  "along three lines: …"). Take them as given, any number.
- **Depth** — "quickly", "a rough take" → quick; "in depth", "thoroughly", "in detail" →
  deep; otherwise **standard**.

## 2. Settle the width (and goal, if unclear)

If the user named the paths, go to step 3 without asking.

Otherwise propose paths with AskUserQuestion, `multiSelect: true`:

- 2–4 options, each a distinct angle the question can be attacked from — not the same angle
  phrased differently. Good axes: viewpoint (user / business / engineering), source type
  (public data / internal docs / our code), dimension (cost / risk / speed), alternative
  (option A / option B / status quo).
- Recommend 1–3 by marking them "(Recommended)" and listing them first. Offer a fourth only
  when the question clearly has more than three meaningful angles.
- Each option's description says in one line what that path covers and where it will look.
- The user can type their own path via "Other" — treat it as a path like any other.

If the goal is unclear, add it as a second question in the same AskUserQuestion call, so the
user answers everything at once.

Don't ask about depth. Announce it instead (step 3) so the user can change it if they want.

## 3. Announce and launch

One line to the user before launching, so they know what to expect:

> Launching 3 analysts (price, support, migration), depth: standard, ~5–10 min.

Then launch **all paths in one message**, one Agent call per path,
`subagent_type: "dk-research:analyst"`,
running in the background. Don't pass `model`: the analysts run on the model the user has
selected. Depth sets the budget and the wait:

| Depth | Budget per path | Expected wait |
|---|---|---|
| quick | 2–3 sources, no cross-check | ~1–3 min |
| standard | 5–10 sources, key claims confirmed twice | ~5–10 min |
| deep | 10–20+, primary sources, everything cross-checked, plus a critic pass (step 4) | ~15–30+ min |

Each analyst's prompt must stand alone — it does not see this conversation:

```
Question: <the full question>
Goal: <what the answer is for>
Path: <name> — <what this path covers and what it does NOT cover (the other paths)>
Depth: <quick|standard|deep>
Sources: <which fit this path: web / project code at <path> / Notion / Gmail>
Language: <the chosen language>
```

Choose sources per path: public facts → web; "how it works in our project" → project code;
"what was already discussed or decided" → Notion, mail. Jira/Confluence need the Atlassian
connector authorized first; if a path needs them and they're unavailable, say so.

While the analysts run, stay available — the user may add context or change the plan.

## 4. Deep only: critic pass

When all paths are done at depth **deep**, launch one more `dk-research:analyst` (with the
same `Language:` line) with the draft
conclusions from all paths under "Draft conclusions to challenge" (critic mode). Fold its
result into the synthesis: downgrade or drop conclusions it breaks, and say so.

## 5. Merge and answer

Don't paste the analysts' reports one after another — the value is in the merge. Answer in
the chosen language, in this shape (headings translated):

```
## <The question, briefly>

**In short:** <the answer in 2–3 lines — what to do or what is true, with overall confidence>

*Width: <paths> · Depth: <level> · <date>*

### Where the paths agree
- [confidence] [fact|inference|assumption] <conclusion supported from several paths> — [n]

### Where they disagree
- <conflict> — <which path says what, and which side the evidence favors, or why it's unresolved>

### By path
**<Path 1>** — <the 2–4 most important findings, with labels and sources>
**<Path 2>** — …

### Open questions
- <what is still unclear> → <which path to dig deeper, and how>

### Sources
[1] <title> — <url> (<date>)
```

- Keep the labels from the analysts: confidence (high / medium / low) and type
  (fact / inference / assumption), written in the chosen language. Raise confidence only when independent paths agree;
  lower it when they conflict.
- Renumber sources into one list; drop duplicates.
- Drop "Where they disagree" if nothing conflicts — but say so in one line; agreement is a finding.
- End "Open questions" with an offer the user can accept in one phrase, e.g.
  "I can dig deeper into the migration path."
- If an analyst failed or ran out of budget, say which path is incomplete and why.
