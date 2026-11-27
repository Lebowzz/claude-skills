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
5. **Scroll the target into view once** (smoothly, unless reduced motion), never fight the person's own scrolling.
6. **Calm motion.** The dim fades in (~700ms); the ring and label arrive a moment later (~300ms delay); the halo pulses
   three times and then stays still. Infinite pulsing reads as nagging.

## Inside windows (dialogs, side sheets)

7. **Guidance continues inside every window**: each field, choice and submit, in order, not just the button that opens
   the window. *Why:* "when a popup window shows up on the side, nothing there helps the new users on what to do."
8. **The card stays visible and pressable above windows** (on the side opposite where sheets open). On a phone, where
   windows fill the screen, the card steps aside once the pointer guides.
9. **Stay on the field being typed in.** Point at "first empty field" *or the focused one*, so the pointer does not jump
   to the next field after one keystroke. Move on to submit once the last field has text.

## Pace and orientation

10. **The person sets the pace.** Each step opens with the card alone; the page dims and the pointer appears only after
    **Show me**. *Why:* the owner found the first version "fast paced… the user doesn't understand where he is."
11. **After each step, say what just happened** in a short green note ("Booked. She is now on the schedule at the time
    you chose."), then introduce the next step.
12. **"You are in: …"** on the card: the page name, or the open window's title.
13. **Page first, then the task.** Arriving on a page or window the tour uses, first explain the page in one line, then
    show the task. *Why:* introducing the task and then "pointlessly talking about our page" is backwards.
14. **The page overview is a wide strip at the top of the page** (or of the open window), not a square popup in the
    middle and not inside the card. *Why:* after "Show me" people look at the page, not the card; a wide strip reads as
    a banner about the page, a square reads as a dialog.
15. **A light glides around the page's edge while the page is being explained** (a conic-gradient ring masked to the
    border, turning every ~3s; still with reduced motion). *Why:* it tells the mind "we are talking about this whole
    page now", not about one button.
16. **One line per overview**, once per page per run. Offer "Tell me more" (lighting the page's sections one by one)
    only where it adds something, and only after the owner agrees.
17. **Orientation before the first task** in the first-run tour: light the main controls one at a time (menu, search,
    alerts, language, account), one line each, "Skip the intro", "Start the tour" on the last.

## The card

18. Title of the tour and "Step n of m", the step's title and why, the "You are in" line, a progress bar, and buttons:
    End tour, Skip this step, Show me. **"Skip" never sits where "Show me" was** (a double press must not skip).
19. **The card moves out of the way** (to the top) when it would cover the target or its label.
20. **Small on phones:** tighter padding, at most three lines of explanation, no "You are in" line, and only the step
    name and buttons once the pointer guides. *Why:* "the card takes up most of the screen… obscuring the page."
21. **The end card** says what was practised, that nothing real changed, and offers "Keep exploring", "Another tour"
    and "Back to my app".

## Special targets

22. **Things drawn on a canvas or in 3D have no DOM button.** Make the object glow and fade in a loop, turn the camera
    to it (back objects hide in the default view), spotlight the whole canvas with a label that says what to look for
    ("Tap part 16: it's the one glowing"), and scroll the canvas into view.

## Words

23. Plain language, the words on the screen in quotes ("New customer (name and phone)"), short sentences, every string
    in every supported language, names and phone numbers in the text so the person knows what to type.
24. Use made-up names that **cannot** appear in the demo data, or people will think a real record is involved.

## Ending and safety

25. Practice says so all the time (a strip: "Practice: nothing you do here is saved", with "Leave practice").
26. Anything that would leave practice (downloads, prints, exports) is stopped with a word on why.
27. Preview-only overlays (e.g. "demo data" badges) must hide while the tour card is up.
