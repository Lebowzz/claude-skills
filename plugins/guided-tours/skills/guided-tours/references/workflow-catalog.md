# Picking and ordering workflows

A good walk-through is a **story with a person in it** that ends in a visible result, not a tour of a feature.

## How to find them

1. Ask who uses the app (owner, front desk, specialist, assistant, accountant) and what each does every day.
2. For each role, list the moments that matter: the first call, the visit, getting paid, closing the day, the follow-up.
3. Turn each into 3–5 steps, each ending in one real action the app records (a booking, a status, a payment, a note).
4. Rank by: how often it happens × how much a new user fears getting it wrong × how good it looks in a demo.

## A shape that works (example from a bookings-and-billing app)

1. **The basics** (first run): book a visit, open a record, record one thing on it, take a payment.
2. **A new customer calls**: add them with name and phone, book their first visit, confirm it, mark them arrived.
3. **Checkout and closing the day**: finish a visit, bill it, take payment, close the till.
4. **Follow-ups / recalls**: who is due, contact them, book them.
5. **The full record**: profile, history, documents, alerts.
6. **From assessment to plan**: record findings, build a plan with options and prices, get it accepted.
7. **A visit and its note**: start, record what was done, write and sign the note.
8. **A safety check in action**: e.g. an order that triggers a warning.
9. **Files and images**: add and view them on the record.
10. **Work sent out**: an order to a supplier or lab, tracked until it comes back.
11. **How is the business doing**: the owner's reports.

## Order of building

- The basics first (it doubles as the first-run tour), then the workflow the client will demo first, then by rank.
- Each workflow needs the practice server to answer its screens: list those routes up front; the effort is mostly there.
- Seed only the data the story needs (a debt to pay, a warning to trigger, a case due today).
- **Check who can really do each step before writing it.** Read both the page (which buttons it shows to whom) and the
  server rule. If an ordinary user cannot do the action ("update my phone number" was HR-only), the tour teaches the
  path they do have (ask HR for it) and shows the direct way only to people allowed it. Never widen the app's rules to
  make a tour work.
- **Once the first tours exist, build the rest in parallel**: one worktree and one builder per tour or pair of tours,
  all given the same written brief (recipe, shared files where they may only add lines, ports, checks, report format).
  Expect conflicts only in the shared lists (events, subjects, the tour registry, the test list): resolve by union.
  Watch for two builders choosing the same marker name for different controls on different pages.
- **Drag-only controls** (an org chart, a board) can be toured: light the thing to drag, put the drop target's name in
  the label, say "drag" on the card, and test with real mouse moves. Prefer a non-drag control when the screen has one.
- **One subject owns each route.** When a later tour needs a route another subject answers, share state through the
  practice server's shared map rather than answering it twice, or the two answers drift apart.
