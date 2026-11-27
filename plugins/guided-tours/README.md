# guided-tours

A Claude Code skill for building **interactive in-app guided tours**: a new user practises real workflows on the app's
real screens, against a practice copy of the data that lives only in the browser, while the tour points at each thing
to tap.

It covers:
- choosing workflows (end to end, one per round) and the first-run "basics" tour;
- the practice layer: a request interceptor and a lazy-loaded in-memory server whose events tick the steps;
- the tour engine: a registry with per-step permissions, targets found through `data-tour` markers, and a tour list;
- the guidance rules learned from real owner feedback (spotlight, guidance inside windows, page-first overviews with a
  gliding edge glow, paced "Show me" steps, recaps, orientation, phone layout, canvas/3D beacons) and why each exists;
- the implementation traps and their fixes, and how to verify on desktop and phone, LTR and RTL.

Files: `skills/guided-tours/SKILL.md` (the workflow) and `references/` (`ux-rules.md`, `implementation.md`,
`workflow-catalog.md`).

Use it by asking Claude for "a product tour", "an onboarding walkthrough", "a practice mode", "a demo of this
workflow", or "a list of tours users can pick from".

## Install

At the prompt of a Claude Code terminal session:

```
/plugin install guided-tours --marketplace Lebowzz/claude-skills
```

From a shell: `claude plugin install guided-tours --marketplace Lebowzz/claude-skills`.
