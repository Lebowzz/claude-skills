# Guidance UX rules, and why

Each rule came from a product owner trying a real build and reacting. The "why" matters more than the rule: when a
new situation comes up, reason from it.

## Pointing at things

1. **Dim + ring + label, not a ring alone.** A ring around a button does not read as "tap here". Dim the page (about
   45% black, 65% in dark mode) except a rounded hole around the target, draw a 3px ring with an offset, and put a short
   label with an arrow beside it ("Book a visit here").
   *Why:* the owner said the buttons "don't really show as if I need to click them".
2. **The dim never blocks.** It is `pointer-events: none`; every tap goes through. Folding the card lifts it so the
   person can look around freely.
   *Why:* a locked page feels like a trap and breaks the "real screens" promise.
3. **Dim only when there is one clear thing to tap.** Mid-form, or inside a window, use ring + label only (the window
   already dims the page, and the person needs to see the other fields).
4. **Labels sit where they cover nothing needed:** beside side-bar links on wide screens, below or above otherwise, and
   *above* a search field or a row of inputs (so results and neighbouring fields stay visible). Keep them on screen:
   lay them in a fixed-width lane, clamp it to the viewport, and point the arrow at the target's centre.
5. **Scroll the target into view** (smoothly, unless reduced motion), never fighting the person's own scrolling: a few
   tries at most, and jump instead of gliding on retries (smooth scrolling can silently fail inside a side sheet).
6. **Calm motion.** The dim fades in (~700ms); the ring and label arrive a moment later (~300ms delay); the halo pulses
   three times and then stays still. Infinite pulsing reads as nagging.

## Inside windows (dialogs, side sheets)

7. **Guidance continues inside every window**: each field, choice and submit, in order, not just the button that opens
   the window. *Why:* "when a popup window shows up on the side, nothing there helps the new users on what to do."
8. **The card stays visible and pressable above windows** (on the side opposite where sheets open). On a phone, where
   windows fill the screen, the card steps aside once the pointer guides.
9. **Stay on the field being typed in.** Point at "first empty field" *or the focused one*, so the pointer does not jump
   to the next field after one keystroke. Move on to submit once the last field has text.
10. **The pointer never drops out.** Every action the card's text asks for has a target, in order, including picking a
    result in a search list and the one field the story needs ("Add a size, like M"). *Why:* the owner found tours
    that "stop the highlighting early"; each gap was an action the text asked for with nothing lit.
11. **A window in the way gets closed.** When a window is open, none of the step's targets is inside it, and one is
    visible behind it, light the window's close button ("Close this window first") after about a second.

## Pace and orientation

12. **The person sets the pace.** Each step opens with the card alone; the page dims and the pointer appears only after
    **Show me**. *Why:* the owner found the first version "fast paced… the user doesn't understand where he is."
13. **After each step, say what just happened** in a short green note ("Booked. She is now on the schedule at the time
    you chose."), then introduce the next step.
14. **"You are in: …"** on the card: the page name, or the open window's title.
15. **Page first, then the task.** Arriving on a page or window the tour uses, first explain the page in one line, then
    show the task. *Why:* introducing the task and then "pointlessly talking about our page" is backwards.
16. **The page overview is a wide strip at the top of the page** (or of the open window), not a square popup in the
    middle and not inside the card. *Why:* after "Show me" people look at the page, not the card; a wide strip reads as
    a banner about the page, a square reads as a dialog.
17. **A light glides around the page's edge while the page is being explained** (a conic-gradient ring masked to the
    border, turning every ~3s; still with reduced motion). *Why:* it tells the mind "we are talking about this whole
    page now", not about one button.
18. **One line per overview**, once per page per run. Offer "Tell me more" (lighting the page's sections one by one)
    only where it adds something, and only after the owner agrees.
18b. **Let people turn the page explanations off.** Every page strip has a second button next to "Got it":
    **"Skip page explanations"**, a label that names exactly what is skipped (not "Skip", which reads as skipping the
    step or the tour, and not "Don't show again", which does not say what). Pressing it hides the strips for the rest
    of this tour and for later tours (remembered per person on the device); a hover title says how to undo it. The tour
    list carries a checkbox, "Explain each page in one line before its task", so the choice is visible and reversible.
    It does not skip the welcome and orientation (they have their own "Skip the intro"). *Why:* the owner liked the
    overviews for a first tour but found them a stop on every page once people know the app; the choice has to be
    offered on the first strip, clearly worded, without hunting for a setting. Consequence: each step's card text must
    stand alone (say where to go and what to press) because the overview may never be shown.
19. **Orientation before the first task** in the first-run tour: light the main controls one at a time (menu, search,
    alerts, language, account), one line each, "Skip the intro", "Start the tour" on the last.

## The card

20. Title of the tour and "Step n of m", the step's title and why, the "You are in" line, a progress bar, and buttons:
    End tour, Skip this step, Show me. **"Skip" never sits where "Show me" was** (a double press must not skip).
21. **The card moves out of the way** when it would cover the target, its label, a menu or list opened from it, or
    anything else the step needs next (e.g. the list a button reveals). Try its usual corner, then the top, then the
    other bottom corner (desktop). *Why:* the card covered the very button a step asked for.
22. **Small on phones:** tighter padding, at most three lines of explanation, no "You are in" line, and only the step
    name and buttons once the pointer guides. *Why:* "the card takes up most of the screen… obscuring the page."
23. **The end card** says what was practised, that nothing real changed, and offers "Keep exploring", "Another tour"
    and "Back to my app".

## The tour list

- **Group the tours and keep them all on screen.** Groups by who does them, a wide layout on desktop (columns, not a
  long list), titles and step counts only on phones. Show the list in the first-run offer too, so people see there is
  more than the basics. *Why:* a flat list of eleven was "too long and confusing" and ran off the screen.
- **Past about a dozen tours, one audience at a time: "Start here" plus tabs.** The two first-run tours sit side by
  side on top; below, one tab per audience ("Everyone", "Team leaders", "HR: setting up", "HR: day to day"), each
  showing how many of its tours are done ("1/6"). The chosen tab lists its tours as rows: an icon, the title, a
  one-line summary, steps and minutes, and "Start" or "✓ Done". The list opens on the tab that fits the person's role
  (or the next with tours left), keeps a fixed panel height so switching tabs does not jump, and on phones the tabs
  become chips that scroll sideways, with the chosen chip scrolled into view. Remember finished tours per person on
  the device. *Why:* the owner found twenty tours in grouped columns "messy" on desktop and phone; tabs show at most
  six rows at once, and the done marks turn the list into progress. Render every panel and hide the others, so tests
  can find a tour, read its group, and open its tab first.
- **Past about fifteen tours, split the biggest audience by purpose**, not alphabet: e.g. "For HR: setting up the
  company" (done once) and "For HR: day to day" (done every week). Cut summaries at two lines, and let the list scroll
  with its bottom line (the page-explanations checkbox, "Not now") pinned in view. *Why:* at twenty tours one screen
  is no longer possible without hiding the summaries, and a choice that scrolls out of sight is a choice nobody sees.
- **Two ways to do the same job are two sibling tours, named so the difference shows** ("Setting up your company by
  hand" beside "… from Entra ID"), listed next to each other. The second one's ending says the ways can be mixed.

## Special targets

24. **Things drawn on a canvas or in 3D have no DOM button.** Make the object glow and fade in a loop, turn the camera
    to it (back objects hide in the default view), spotlight the whole canvas with a label that says what to look for
    ("Tap part 16: it's the one glowing"), and scroll the canvas into view. The glow must be **unmistakable**: tint the
    object's own colour toward the accent, not just add light (light added to white stays white). The camera must find
    it on the very first step, not two steps in.

## Words

25. Plain language, the words on the screen in quotes ("New customer (name and phone)"), short sentences, every string
    in every supported language, names and phone numbers in the text so the person knows what to type.
26. Use made-up names that **cannot** appear in the demo data, or people will think a real record is involved.

## Ending and safety

27. Practice says so all the time (a strip: "Practice: nothing you do here is saved", with "Leave practice").
28. Anything that would leave practice (downloads, prints, exports) is stopped with a word on why.
29. Preview-only overlays (e.g. "demo data" badges) must hide while the tour card is up.
