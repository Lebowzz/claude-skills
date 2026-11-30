# Implementation patterns (React + TypeScript; adapt to the stack)

Working shapes, trimmed. Adapt names, styling (Tailwind shown) and the i18n call to the project.

## 1. The practice seam

```ts
// api/http.ts
type Interceptor = (url: string, init: RequestInit & { method: string }) => Promise<Response> | null;
let interceptor: Interceptor | null = null;
export const setRequestInterceptor = (fn: Interceptor | null) => { interceptor = fn; };

async function send(url: string, init: RequestInit) {
  const method = (init.method ?? 'GET').toUpperCase();
  const practised = interceptor?.(url, { ...init, method });
  if (practised) return practised;        // null = let it through (e.g. sign-out, which also ends practice)
  return fetch(url, init);
}
```

```ts
// practice/mode.ts (sketch)
export async function startPractice(profile, queryClient, tour = 'basics') {
  const [{ buildState }, { PracticeServer }] = await Promise.all([import('./server/data'), import('./server/server')]);
  const server = new PracticeServer(buildState(profile), onEvent);    // lazy: normal users never load it
  await queryClient.cancelQueries();
  setRequestInterceptor((url, init) => {
    const path = new URL(url, location.href).pathname;
    if (path.startsWith('/api/auth/') && init.method !== 'GET') { endPractice(null); return null; }
    return server.handle(url, init);
  });
  set({ active: true, tour, steps: stepsFor(profile, tour), done: [], made: {} });
  await queryClient.resetQueries();      // every screen reloads from practice
}
export function endPractice(queryClient) {
  setRequestInterceptor(null); clearAllDrafts(); set(IDLE);
  queryClient?.cancelQueries().then(() => queryClient.resetQueries());   // nothing from practice survives
}
```

Practice server: `routes: { method, pattern: RegExp, handle(match, query, body), status? }[]`; unknown routes return
a 4xx "not in practice" and emit `{ kind: 'refused' }`. Mutations emit events:

```ts
export type PracticeEvent =
  | { kind: 'booked'; customerId: string; appointmentId: string }
  | { kind: 'customerAdded'; customerId: string }
  | { kind: 'status'; appointmentId: string; status: string }
  | { kind: 'paid'; customerId: string; amount: number }
  | { kind: 'refused'; method: string; path: string };
```

## 2. Tour registry and completion

```ts
export const TOURS = {
  basics: { start: '/', steps: [['book', P.SchedulingWrite], ['open', P.CustomersRead], ['record', P.RecordsWrite], ['pay', P.BillingWrite]] },
  newCustomer: { start: '/schedule', steps: [['addCustomer', P.CustomersWrite], ['bookNew', P.SchedulingWrite], ['confirm', P.SchedulingWrite], ['arrive', P.SchedulingWrite]] },
} as const satisfies Record<string, { start: string; steps: ReadonlyArray<readonly [string, string]> }>;
export type TourId = keyof typeof TOURS;
export type TourStep = (typeof TOURS)[TourId]['steps'][number][0];

function onEvent(e: PracticeEvent) {
  if (snapshot.tour === 'newCustomer') {
    if (e.kind === 'customerAdded') { set({ ...snapshot, made: { customerId: e.customerId } }); complete('addCustomer'); }
    // Only the record this tour made counts.
    if (e.kind === 'booked' && (!snapshot.made.customerId || snapshot.made.customerId === e.customerId)) { /* remember appointmentId */ complete('bookNew'); }
  }
}
```

## 3. Targets

```ts
export function targetsFor(step, pathname, made): { selector: string; hint: string; side?: 'above' | 'below' }[] {
  switch (step) {
    case 'addCustomer': return [
      { selector: '[data-tour="quick-first"]:is(:placeholder-shown, :focus)', hint: 'quickFirst', side: 'above' }, // stays while typing
      { selector: '[data-tour="quick-last"]:is(:placeholder-shown, :focus)', hint: 'quickLast', side: 'above' },
      { selector: '[data-tour="quick-phone"]:placeholder-shown', hint: 'quickPhone', side: 'above' },
      { selector: '[data-tour="quick-create"]:not(:disabled)', hint: 'quickCreate' },
      { selector: '[data-tour="quick-add"]', hint: 'quickAdd' },                          // opens the sub-form
      pathname === '/schedule' ? { selector: '[data-tour="new-appointment"]', hint: 'newAppointment' } : { selector: 'a[href="/schedule"]', hint: 'schedule' },
    ];
    case 'confirm': return [
      { selector: '[data-tour="confirm"]', hint: 'confirmIt' },                           // in the open window
      ...(made.appointmentId ? [{ selector: `[data-event="${made.appointmentId}"]`, hint: 'openVisit' }] : []), // else that visit
    ];
  }
}
```

Useful selector tricks: `:not(:disabled)` (point at submit only when it can be pressed), `:not(:has(input:checked))`
(an unanswered choice), `nav a[href=…]` before other links to the same place (the tab, not a badge that links there).

## 4. Following the target

Poll every 250ms plus scroll/resize (cheap, and survives any re-render). While a window is open, only targets inside it
count. Report the window too (its title for "You are in", and which known window it is, by its markers).

```ts
function useTarget(targets, cardRef) {
  const [seen, setSeen] = useState({ found: null, dialog: null, kind: null });
  const key = JSON.stringify(targets);                    // stable dependency for an inline array
  useEffect(() => {
    const list = JSON.parse(key); const scrolled = new WeakSet();
    const measure = () => {
      const dialog = document.querySelector('[role="dialog"][data-state="open"], [role="alertdialog"][data-state="open"]');
      const title = dialog ? dialog.querySelector('h2')?.textContent?.trim() ?? '' : null;
      let hit; for (const t of list) {
        const el = [...document.querySelectorAll(t.selector)].find((e) => isShown(e) && (!dialog || dialog.contains(e)));
        if (el) { hit = { el, t }; break; }
      }
      // … measure the box, scroll into view once, pick the label side, decide whether the card must move up,
      // and setSeen only when something changed (compare fields) to avoid re-render storms.
    };
    measure(); const timer = setInterval(measure, 250);
    addEventListener('scroll', measure, true); addEventListener('resize', measure);
    return () => { clearInterval(timer); removeEventListener('scroll', measure, true); removeEventListener('resize', measure); };
  }, [key, cardRef]);
  return seen;
}
```

## 5. The spotlight

```tsx
<div aria-hidden className={cn('pointer-events-none fixed inset-0', inDialog ? 'z-[55]' : 'z-[45]')}>
  {inDialog ? null : <div className="fixed rounded-xl shadow-[0_0_0_200vmax_rgb(0_0_0/0.45)] animate-in fade-in-0 duration-700" style={hole} />}
  <div className="fixed rounded-xl ring-[3px] ring-primary ring-offset-2 animate-in fade-in-0 duration-500 delay-300 fill-mode-both" style={hole} />
  <div className="fixed rounded-2xl ring-4 ring-primary/40 motion-safe:animate-pulse" style={{ ...halo, animationIterationCount: 3, animationDelay: '800ms' }} />
  {/* Label lane: fixed width, laid out LTR so justify means the same in RTL; text keeps the page's direction. */}
  <div className="fixed flex" style={{ ...lane, width: W, direction: 'ltr', justifyContent: justify }}>
    <span className="absolute size-2.5 rotate-45 bg-primary" style={arrow} />
    <div className="relative rounded-xl bg-primary px-3 py-2 text-sm font-semibold text-primary-foreground animate-in fade-in-0 delay-300 fill-mode-both"
         style={{ direction: document.documentElement.dir }}>{label}</div>
  </div>
</div>
```

The dim is one box whose huge `box-shadow` covers the rest of the screen: no SVG masks, works everywhere. Key the
spotlight by the hint so it fades in again when the target changes.

**Trap: animations that use `transform`.** An enter animation on the element that is positioned with
`translateY(-50%)` overrides that transform: put the animation on an inner element.

**Trap: z-order.** Dialog overlays sit around z-50. Draw the ring and label above (z-55) when the target is inside a
window or a menu, below the card (z-45/46) otherwise. Keep the dim layer a separate element that always stays at z-45
and lift only the ring and label: a menu opened from a page (not a window) is then lit without being dimmed.

## 5a. Where the card goes; scrolling; the close-window fallback

```ts
type CardAt = 'end' | 'up' | 'start';
// `avoid` = the target's box joined with its open menu or list (closest [role=menu], [role=listbox], popper
// wrapper) and with the element named by the target's optional `keepClear` selector.
function cardPlace(avoid: DOMRect, cardH: number, w: number, h: number): CardAt {
  const reach = 24, cardW = Math.min(420, w - 32), rtl = document.documentElement.dir === 'rtl';
  const hits = (x: number, y: number) =>
    !(avoid.right + reach < x || avoid.left - reach > x + cardW || avoid.bottom + reach < y || avoid.top - reach > y + cardH);
  const endX = rtl ? 16 : w - cardW - 16, startX = rtl ? w - cardW - 16 : 16, bottom = h - cardH - 40;
  if (!hits(endX, bottom)) return 'end';
  if (!hits(endX, 72)) return 'up';
  return w >= 640 && !hits(startX, bottom) ? 'start' : 'up';
}
```

A target can carry `keepClear: '[data-tour="suggestions"]'` when pressing it reveals something the next step needs.

**Scrolling:** keep a `WeakMap<Element, { tries, at }>`; scroll at most 3 times per element, 900ms apart, `smooth` the
first time and `auto` after (smooth scrolling silently did nothing inside one side sheet).

**Close-window fallback,** inside `measure`: when a dialog is open, no target matches inside it, and some target matches
*outside* it, note the time; after ~1.2s point at the dialog's close button with the hint "Close this window first".
Mark close buttons with `data-dialog-close` in the shared dialog component, and prefer one with visible text over the
corner X. Reset the timer as soon as something matches inside again.

## 6. A card that floats over modal windows

Modal dialog libraries (Radix and friends) disable pointer events outside the dialog and close on outside clicks. To
keep the tour card (and the overview strip) usable over an open window:

```ts
// components/ui/dialog.tsx
let besidePress: Event | null = null;
document.addEventListener('pointerdown', (e) => {
  besidePress = (e.target as Element | null)?.closest?.('[data-beside-windows]') ? e : null;
}, true);

function besideWindows(guard, own) {
  return (event) => {
    // Remembered at pointer-down: by the time the dialog asks (on the click), the pressed button may be gone
    // ("Show me" re-renders as "Skip"), so `event.target.closest(...)` on a detached node would fail.
    if (event.detail.originalEvent === besidePress || event.target?.closest?.('[data-beside-windows]')) { event.preventDefault(); return; }
    guard.onInteractOutside?.(event); own?.(event);
  };
}
// <DialogPrimitive.Content … onInteractOutside={besideWindows(guard.contentProps, props.onInteractOutside)}>
```

The card gets `data-beside-windows` and `pointer-events-auto` (the library set `pointer-events: none` on body).

## 7. The page overview strip and the gliding glow

The strip: a fixed, wide (max ~48rem) card at the top of the page under the header (or at the top of the open window's
rectangle), soft dim behind it on pages, Enter/Escape = "Got it". Not a dialog of its own (role="dialog" without the
library), so it never fights the window under it. Use a container query so text and button stack when it sits over a
narrow window.

```css
@property --tour-glow-angle { syntax: '<angle>'; inherits: false; initial-value: 0deg; }
@keyframes tour-glow-turn { to { --tour-glow-angle: 360deg; } }
.tour-glow {
  padding: 4px; border-radius: 1rem;
  background: conic-gradient(from var(--tour-glow-angle), transparent 0deg, transparent 150deg,
    color-mix(in oklch, var(--primary) 50%, transparent) 260deg, var(--primary) 330deg,
    color-mix(in oklch, var(--primary) 40%, white) 350deg, transparent 360deg);
  mask: linear-gradient(#000 0 0) content-box exclude, linear-gradient(#000 0 0);   /* keep only the border band */
  animation: tour-glow-turn 3.2s linear infinite;
}
.tour-glow-soft { padding: 14px; filter: blur(8px); opacity: 0.7; }    /* a second, blurred copy behind */
```

**Trap:** the glow must sit *above* the strip's dim layer (z one higher), or it is invisible. Verify the animation runs
by reading `getComputedStyle(el).getPropertyValue('--tour-glow-angle')` twice.

**"Skip page explanations"** (ux rule 18b). Keep the choice per person, outside the tour snapshot (which resets when a
tour ends), and gate only the page overviews on it, not the welcome strip:

```tsx
const explainKey = (email: string) => `app.tours.explainPages.${email.toLowerCase()}`;
const readExplain = (email: string) => { try { return localStorage.getItem(explainKey(email)) !== 'off'; } catch { return true; } };

const [explainSet, setExplainSet] = useState<boolean | null>(null);
const explainPages = explainSet ?? readExplain(email);
const setExplainPages = (on: boolean) => { try { localStorage.setItem(explainKey(email), on ? 'on' : 'off'); } catch {} setExplainSet(on); };

const pendingOverview = overview && explainPages && !s.seen.includes(overview.key) ? overview : null;

<Overview … onDone={markSeen}>
  <button className="btn btn-ghost" onClick={() => setExplainPages(false)}
    title="Go straight to each task without this summary of the page. Turn it back on from the list of tours.">
    Skip page explanations
  </button>
</Overview>
// in the tour list:
<label><input type="checkbox" checked={explainPages} onChange={(e) => setExplainPages(e.target.checked)} />
  Explain each page in one line before its task</label>
```

Keep "Got it" the focused, primary button (Enter still means "Got it"), so a quick Enter never turns explanations off.
Test it: press the skip on the first strip, go to the next page and assert no strip appears and the card shows the
task, end the tour, open the list and assert the checkbox is unticked, tick it and assert the stored value is "on".

## 8. Canvas / 3D targets: a beacon

A tiny external store (`setBeacon(id | null)` / `useBeacon()`) in a shared lib, so the tour and the canvas
feature do not import each other. The canvas component takes `beacon` and, in its frame loop, modulates the object's
emissive light; with on-demand rendering, it requests the next frame while a beacon is set:

```ts
useFrame((state) => {
  if (beacon !== null) {
    scene.glow(beacon, still ? 0.8 : (1 - Math.cos((performance.now() / 1600) * Math.PI * 2)) / 2);
    if (!still) state.invalidate();
  }
});
useEffect(() => { if (beacon !== null) api.focusOn(beacon, /* distance */ 95); }, [beacon]);   // turn the camera to it
```

The next normal scene update restores the material, so clearing the beacon needs no cleanup (make sure it restores
even when the object's target colour did not change: keep a `glowing` flag).

**Trap: emissive light on a white object is invisible.** Blend the base colour toward the accent as well:
`material.color.copy(base).lerp(ACCENT, 0.25 + 0.6 * amount); material.emissive.copy(ACCENT); material.emissiveIntensity = 0.1 + 0.45 * amount;`

**Trap: the camera misses on the first step.** World matrices are not computed before the first frame, so reading an
object's world centre then gives the origin. Call `object.updateWorldMatrix(true, false)` before reading it. The tour spotlights the
canvas wrapper (`data-tour="model-3d"`) with "Tap X: it's the one glowing".

## 9. Orientation tips

Reuse the spotlight with a wider lane (~300px) and a card as its content (count, title, one line, "Skip the intro",
Next / "Start the tour"). Force `side: 'below'` for header controls; beside a control near the top of the screen,
start the lane level with it instead of centring (or the card runs off the top).

## 10. Testing

- Unit: the practice server (book → shows on the calendar; pay → balance follows; unknown → refused); practice mode
  (no network while practising; steps tick from real actions in any order; actions on another record do not count;
  sign-out ends practice).
- Browser: drive with small scripts (`document.querySelector('[data-tour="…"]').click()`, read the card's `innerText`
  and the label's text after each action), screenshot the moments that matter; real typing for inputs
  (`computer.type`) because setting `.value` does not reach React state.
- Phone width: an iframe of the same page at 390×780; start the tour inside it via `iframe.contentDocument`.
- Radix menus open on `pointerdown`, not `click`, when scripted.
- **A small harness** injected into the page saves hours on long flows: `state()` (card text, lit label, the element
  under the ring), `go()` (dismiss strips, press Show me), `tap()` (fire pointer and mouse events on whatever is lit),
  `type(v)` (set the lit input's value through the native value setter, then fire `input`, which does reach React).
  Loop `go()`, `state()`, `tap()`/`type()`; when nothing is lit before the end card, you have found a pointer gap.
- Pickers a script cannot drive (native file dialogs, canvas taps): set files with `DataTransfer`, or do them by hand.

## 11. Growing to many tours

- **One file per subject** in the practice server (`treatment.ts`, `notes.ts`, `labs.ts`, …) on a shared `kit.ts`
  (route builders, JSON answers, the event union). The main server spreads each subject's routes *first*, so they win
  over any older empty placeholder for the same path; delete the placeholders as you go.
- **Routes may be async** (`await route.handle(...)`), e.g. to read an uploaded image's size.
- **Seed one record per story, with fixed ids**: the customer waiting today, the one with an allergy, the overdue
  follow-up, the finished work waiting to be billed. Put the ids in a tiny module the tour can import without loading
  the practice server.
- **Each tour remembers what it made** (`made.planId`, `made.caseId`, …) and its event handler only ticks steps for
  that record, so acting on another record does not count.
- **Steps can tick from three places**: a server event (something saved), the location (being on a page), or a window
  opening (the tour already knows which window is open by its markers).
- **Watch for screens that load data by themselves.** A report page that also loads the previous period for comparison
  will look like "the person changed the period". Record what was loaded before the step, and tick only on something
  new.
- **Step titles need the same name variables as bodies** ("Call {{name}}"), or the raw placeholder shows.
- **Quote the real button labels** in each language. Read them from the app's locale files rather than guessing.
- **Invented figures for reports.** A practice dataset holds a day or two of activity, so reports and charts would be
  empty. Generate steady, made-up figures for the past months (the same day always gives the same numbers) and say in
  the tour that they are invented.

## 12. More traps

- **Menus opened from a window render outside it** (a portal). If targets are limited to the open window, also accept
  elements inside `[role="menu"]`, or the pointer never reaches the menu item.
- **Tabs hidden under "More"** on narrower screens: target the tab link (`a[href=…]`, which also matches the menu item
  once open), then fall back to the "More" button.
- **Custom drop-downs** (a button plus a hidden native `<select>`): `:has(option:checked)` on the visible part does not
  work. Key off something that changes with it, such as the form's submit button still being disabled.
- **`:placeholder-shown` only works when the input has a placeholder.** Otherwise add a small attribute that reflects
  the state (`data-filled`).
- **File uploads in practice.** The interceptor must pass `FormData` bodies through untouched. Keep each uploaded file
  as an object URL in a tiny registry keyed by document id; the app's file, thumbnail and content URL builders check it
  first; free the URLs when practice ends. Images then show in thumbnails and viewers without any request.
- **Building many tours in one go surfaces real bugs** (in one app, a drug list printed a three-language object instead
  of its text). Fix them in the app, not only in the practice data, and tell the user.
