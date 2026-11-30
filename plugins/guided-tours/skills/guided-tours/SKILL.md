---
name: guided-tours
description: Build interactive, in-app guided tours ("practice tours", walk-throughs, onboarding demos, product tours, first-run tutorials, sales demos) where a new user does real workflows on the app's real screens against a safe practice copy of the data, guided step by step with a spotlight, labels, page overviews and a tour card. Covers choosing the workflows, the practice-data layer (request interceptor + in-memory server), the tour engine, the guidance UX rules learned from real owner feedback, per-workflow recipes, and testing on desktop and phone, in LTR and RTL. Use it whenever the user wants to add a demo, walkthrough, tutorial, product tour, onboarding, "show new users how to…", a guided practice mode, or a list of tours to pick from, in any web app (React-first, but the rules apply anywhere), even if they don't say "tour".
---

# Guided tours: let people learn by doing, on the real screens

You are building walk-throughs where a person learns a workflow by **doing it for real on the app's real screens**, on practice data, while the tour points at each thing to tap. Not screenshots, not a video, not a slideshow of tooltips over a frozen page.

Three outcomes matter, in this order:

1. **Nothing real changes.** Practice never reads or writes real data, and real data never shows in practice.
2. **The person never gets lost.** At every moment they know where they are, what this page is for, what to do next and why. They set the pace.
3. **It stays maintainable.** Tours find their targets through stable markers, steps tick themselves from real actions, and adding a workflow is a recipe, not a rewrite.

Read `references/ux-rules.md` before designing any guidance; it holds the rules and the reasons behind them (each came from a real owner reacting to a real build). Read `references/implementation.md` when you write the code; it holds working patterns and the traps that cost hours. `references/workflow-catalog.md` helps pick and order workflows.

## Phase 0: Settle the few decisions that are the user's

Ask only what you cannot infer, one question at a time, with a recommendation:

- **Where does practice data live?** Recommend **in the browser only** (an in-memory fake server behind a request interceptor): zero server risk, nothing to clean up, works offline in a static preview. The alternative (a sandbox tenant on the server) is heavier and risks leaks.
- **Which languages and directions?** Every tour string goes through the app's i18n; RTL must work (labels, arrows, card placement).
- **Who sees which tour?** Each step needs the permission of the real screen it uses; a tour is listed only when the person can do all its steps.

Everything else (copy, colours, timings) has a sensible default below; decide it and note it.

## Phase 1: Choose workflows, end to end, one at a time

- List 6–10 **real workflows** the client would demo, each end to end ("A new customer calls → added → booked → confirmed → arrives"), not features ("the calendar"). See `references/workflow-catalog.md`.
- Start with **"The basics"**: the 3–5 things everyone does daily. It is the first-run tour, offered once per person per device, and replayable from the account menu.
- Build **one workflow per round**, show it, take feedback, then the next. Feedback on the first one reshapes all the others; building ten at once wastes nine.

## Phase 2: The practice layer (build once)

Goal: the real screens run unchanged on made-up data.

1. **One seam:** the app's HTTP helper gets `setRequestInterceptor(fn | null)`. While practising, every request goes to the practice server; return `null` from the interceptor to let a request through (e.g. sign-out, which also ends practice).
2. **Practice server:** in-memory state built from a seed (a few customers, a schedule for today, one open invoice…), a route table (`GET /api/x`, `POST /api/y`), and **lazy-loaded** so normal users never download it.
3. **Events:** mutations emit domain events (`booked`, `customerAdded`, `status`, `paid`, `recorded`). The tour ticks steps from these, never from "Next" buttons.
4. **Refuse the rest politely:** unknown routes return a clear "not in practice" error and emit `refused`. Direct links that bypass the HTTP helper (file downloads, prints, exports, `window.open` to `/api/…`) are intercepted and explained ("Files are not part of practice").
5. **Leaving practice** clears the query cache, drafts and anything else remembered, so practice data never appears in the real app.
6. **Test it:** a unit test proves no request reaches the network while practising and that it does again after.

Every new workflow later adds the routes its screens call. Check the network tab or the refused events to find them.

## Phase 3: The tour engine (build once)

- **Registry:** `TOURS = { basics: { start: '/', steps: [[step, permission], …] }, … }`. `stepsFor(profile, tour)`, `toursFor(profile)`.
- **Snapshot store** (tiny external store + `useSyncExternalStore`): `{ active, tour, steps, done, made }`. `made` remembers what the person created (the new customer's id, their booking's id) so the next steps point at *that* record and only *its* changes count.
- **Completion:** event → step mapping per tour; some steps complete from location (being on the record's page). Steps can complete out of order.
- **Targets:** `targetsFor(step, pathname, made)` returns an ordered list of `{ selector, hint, side? }`. The first one visible wins. **Targets inside an open window come first**, the page's own buttons after. Selectors use stable `data-tour="…"` markers added to the real components, never text or CSS classes.
- **Tour list:** a dialog listing the tours this person can do, **grouped by who does them** ("Start here", "Front desk", "Day to day", "Records"…). On desktop it is wide, not long: the basics as one wide band, the groups side by side in columns, everything visible without scrolling. On phones only titles and step counts show. Each tour is one big button. The first-run offer shows this same list (basics highlighted, plus "Not now"), so the other tours are visible from the start. The end card offers "Another tour".

## Phase 4: Guidance UX (the part people judge)

Apply every rule in `references/ux-rules.md`. The flow they produce:

1. **Page first.** Arriving on a page or window the tour uses shows a **wide strip at the top** of it with a one-line overview ("Schedule: every booking, by staff member and time") while a **light glides around the page's edge**. "Got it" dismisses it. Each page or window is explained once per run. Next to "Got it", **"Skip page explanations"** turns the strips off for this person (remembered on the device), so the next pages go straight to the task; a checkbox in the tour list ("Explain each page in one line before its task") turns them back on. The card's own text must therefore say what to do and where without the overview.
2. **Orientation (first tour only).** After the welcome strip, light the main controls one at a time (menu, search, alerts, language, account) with one line each, "Skip the intro", and "Start the tour" on the last.
3. **The task card** shows the step: title, why, "You are in: …", progress, and **Show me**. Nothing dims until they press it.
4. **Spotlight:** the page dims except a hole around the target, with a ring and a short label with an arrow ("Book a visit here"). Taps pass through. Inside windows: ring and label only, no extra dim.
5. **Inside windows:** keep pointing at every field, choice and submit, in order; stay on a field while it is being typed in. **Point at everything the card's text asks for** (pick the person in a search list, tick the item, fill the one field the story needs), or the pointer drops out mid-step. If a window blocks the next step (the target is behind it), light the window's close button with "Close this window first" after about a second.
6. **After each step:** a green "what just happened" note on the card, then the next step.
7. **Canvas/3D targets:** make the object itself glow in a loop, turn the camera to it, and spotlight the whole canvas.

## Phase 5: Recipe for each new workflow

1. Write the steps as the person would say them, each ending in one real action.
2. Add the practice routes the screens need, with events for the completing actions. Seed the data the story needs (a debt to pay, a warning to trigger…), using made-up names that cannot collide with the demo seed.
3. Add `data-tour` markers to every control the tour points at, including inside windows.
4. Add the step's targets (window-first; each field, then submit), its texts (title, body, recap) and hint labels in **every** language, plus a one-line overview for any new page or window.
5. Register the tour with its start page and permissions.
6. Add a test that runs the workflow through the practice server and asserts each step ticks, and that acting on another record does not. Many tours: see "Growing to many tours" in `references/implementation.md`.
7. Walk it in the browser (Phase 6), then show it to the user and ask for the next one.

## Phase 6: Verify like a new user

- Walk every tour start to finish in a browser at **desktop and phone width** (a 390px iframe of the same page works when resizing is unreliable), in **LTR and RTL**, light and dark, and with reduced motion.
- At each step check: is the target lit, does the label cover anything needed, is the card covering the target or a menu opened from it (it should move to a free corner), can the card's buttons be pressed while a window is open, does the window stay open.
- **Run every tour to its end card**, not just the first steps. "The highlighting stops early" is the most common fault, and it hides in the last windows of each flow.
- Drive long flows with small scripts that click by `data-tour` and read the card's and label's text; take screenshots at the moments that matter. If screenshots time out (heavy WebGL pages), read the DOM instead, or open a fresh tab.
- Hot reload usually ends practice: restart the tour after each edit rather than debugging a stale state.
- Run the project's full checks (lint, types, locale parity, tests) before reporting.

## Pitfalls that cost the most time

See `references/implementation.md` for fixes. In short: a click on a card that floats over a modal dialog closes the dialog (and the pressed button may already be gone when the dialog checks); fade-in animations that use `transform` break a translated positioning wrapper; a spotlight under a dialog's overlay is invisible; a glow under a dim layer is invisible; "first empty field" targets jump away after one keystroke; the same button position for "Show me" and "Skip" lets a double press skip; preview-only badges overlap the tour card; made-up names collide with demo data; menus opened from a window sit outside it; tabs hide under "More" on narrow screens; custom drop-downs and inputs without placeholders defeat CSS state selectors; screens that load data by themselves can tick a step the person never did; smooth scrolling silently does nothing inside some scroll containers; the card covers a drop-down that opens under the target; a 3D glow made of emissive light alone is invisible on a white object, and the camera misses its target on the first frame.

## When reporting to the user

Say what changed in plain words, what you tested (device, language) and what you did not, give the preview link, and ask one question: usually which workflow to build next. Commit and push only when asked.
