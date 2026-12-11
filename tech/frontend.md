# Frontend and UI/UX plan

> Early research notes, kept as background. [PLAN.md](../PLAN.md) and [TECH_PLAN.md](../TECH_PLAN.md) are the current plan and win where this differs.

11 December 2026. Planning only. Builds on PLAN.md (mainly section 5). **[UNVERIFIED]** marks anything not yet checked or tested.

## 1. Stack

Versions read from the npm registry on 11 December 2026. Pin exact versions and commit the lock file.

| Part | Choice | Why | Main rejected option |
|---|---|---|---|
| Framework | React 19.3.1, single-page app | Fixed by PLAN. Served by the counter computer | Next.js: server rendering gives nothing on a LAN |
| Language | TypeScript 6.0.x, strict | typescript-eslint 8.75 supports only below 6.1 | TypeScript 7.0.2: revisit when lint tools support it |
| Build | Vite 8.4.2 (Node 20.19+ or 22.12+) | Fast, static output | Webpack: more setup |
| Routing | TanStack Router 1.171 | Typed routes and search filters for reports | React Router: weaker typing |
| Server data | TanStack Query 5.108 plus one WebSocket for "this changed" messages | Caching, retries, refetch after reconnect | Hand-written fetch and sockets |
| Screen state | Zustand 5.1 for selection, filters, open panels only | Small. Orders and money stay on the server | Redux Toolkit: too much ceremony |
| Components | React Aria Components 1.23 | Strong keyboard, touch and screen-reader behaviour, unstyled | Base UI: good, but React Aria is stronger for keyboard and number input |
| Styling | Plain CSS, CSS Modules, custom-property tokens | Full control, no default "template" look | Tailwind 4 + shadcn/ui: the stock look the owner wants to avoid; Tailwind 4 also needs Chrome 111+ or Safari 16.4+ |
| Icons | lucide-react 1.90 (ISC), bundled SVG | One consistent line set | Mixing sets, or icon fonts |
| Fonts | IBM Plex Sans variable + Noto Sans Tamil, via Fontsource packages (OFL) | Works offline, not the usual Inter default, has the rupee range (latin-ext) | Google Fonts link: needs internet. Segoe UI: differs on phones |
| Tests | Playwright (keyboard flows, screenshots, axe checks), Vitest | Proves speed and keyboard promises | Manual testing only |

Rules:
- No CDN links of any kind. Load both `latin` and `latin-ext` font files, or the rupee sign falls back.
- Plex tabular digits and the rupee glyph shape: check on screen **[UNVERIFIED]**.
- Money arrives as integer paise and is formatted by one function (en-IN grouping, 2 decimals). The UI never does its own money arithmetic. Any instant preview uses the same shared calculation package as the server, and the server's figure is final.
- All visible text sits in one typed English file from day one, so Tamil can be added without hunting through screens.
- Set Vite's build target to the oldest real device in the restaurant (need the list of phones and tablets).

## 2. Design system

**Character:** a dense working tool, like good accounting software. Flat surfaces, 1px lines, small radius, no decoration. Keep the layout study's three-column workflow; replace its dark grey slabs, text symbols and emoji.

### 2.1 Colour tokens

| Token | Light | Dark | Use |
|---|---|---|---|
| bg | #F3F4F5 | #121417 | App background |
| surface | #FFFFFF | #1B1E23 | Panels, rows, dialogs |
| line | #DDE0E4 | #2E333A | Dividers (decorative only) |
| control | #7D848D | #6E7681 | Input and button borders |
| text | #1B1F24 | #E8EAED | Main text |
| muted | #565D66 | #A7AEB8 | Secondary text |
| danger | #B3261E | #FF8A80 | Errors, cancel, late |
| warn | #8A5300 | #F2B84B | Waiting too long |
| ok | #1E6B3A | #6FCF97 | Done, connected |
| focus | #0B57D0 | #8AB4F8 | Focus ring |

Text, muted and meaning colours pass 4.5:1 on bg and surface; control borders pass 3:1 (calculated).

**Brand colour** is used only for the main button, selected tab or category and selected row marker. Presets (white text, all above 6:1): Slate #33414F (default), Brick #A3342B, Leaf #1F6B47, Navy #1F4E86, Clay #8A4B12. Dark mode needs its own tint of each **[UNVERIFIED]**. With Brick or Clay, brand sits close to danger or warn, so destructive actions are always outlined, with an icon and a verb, never a filled brand-like button.

### 2.2 Table status (colour is never the only signal)

| Status | Light fill / edge | Dark fill / edge | Printed word | Shape cue |
|---|---|---|---|---|
| Free | surface / control | surface / control | none, name only | Dashed border |
| Ordering (not sent) | #D6E8FA / #1D6FB8 | #17324D / #6FB1F0 | NEW | Solid, pencil icon |
| In kitchen | #FCE9A6 / #8F6A00 | #46390A / #E5C04A | KOT | Thick top bar, pot icon |
| Bill printed | #E8DAF0 / #7B4B94 | #38264A / #C39BDA | BILL | Double border, receipt icon |
| Paid, to clear | #D3EBDD / #1F7A55 | #143D2C / #63C597 | PAID | Solid, check icon |
| Late (added on top) | danger corner | danger corner | minutes in bold | Clock-alert icon |

The violet fill is a status colour only, never branding. Before sign-off, check the table view in greyscale and in red-green and blue-yellow simulators **[UNVERIFIED]**. Veg and non-veg use the familiar square marks (dot for veg, triangle for non-veg) with a hidden text label; confirm the current FSSAI shapes **[UNVERIFIED]**.

### 2.3 Type, spacing, density

| Role | Size / line (px) | Weight |
|---|---|---|
| Small label, column head | 12 / 16 | 600 |
| Body, table cells | 14 / 20 | 400 |
| Item tile, cart line, buttons | 15 / 20 | 500 |
| Section title | 18 / 24 | 600 |
| Total to pay | 28 / 32 | 700 |
| Kitchen screen item | 22 / 28 | 600 |

- Spacing steps: 4, 8, 12, 16, 24, 32. Radius: 4 on controls, 6 on dialogs. Shadow only on dialogs and menus.
- Amounts and quantities: right-aligned, tabular digits.
- Density by device, not a user slider: counter (rows and buttons at least 44px), waiter phone (48px), kitchen (64px "Ready" button), reports and settings (36px rows, mouse use).
- Tamil needs taller lines and wider buttons. No fixed-width text buttons.
- Motion: under 150ms, only to show cause and effect. Respect "reduce motion".

## 3. Screens by stage

**Stage 0 (design only):** billing, table view, settle dialog, manager PIN, kitchen card, offline banner.

**Stage 1**

| Screen | Layout notes |
|---|---|
| First-time setup | Step list on the left, one form per step, resumable. Tax type and price-includes-GST have no preselection |
| Login | Staff tiles + large PIN pad; typing works too |
| Billing (counter, 1366×768 minimum) | Categories ~140px, item grid, cart ~420px. Search and short code on top. Cart: order type, table/customer, lines (qty, item, add-ons, amount), totals broken out as in PLAN 4.1, actions pinned at bottom: KOT, Hold, Settle. About 8 lines visible without scrolling **[UNVERIFIED]** |
| Item options | Side panel over the grid for add-ons and spice; defaults preselected, Enter accepts |
| Settle | One dialog: total, payment rows (split), cash received and change, tip, due (needs customer). Cash preselected |
| Table view | Areas as sections, compact tiles with name, status word, minutes, amount. Move, merge, split from a table menu, not drag-only |
| Takeaway and delivery list | Dense rows: token, name, phone, status, amount, delivery person |
| Waiter phone (360px) | Tables, then menu with search, then a bottom order bar with "Send KOT". No settle unless the role allows it |
| Kitchen screen | Columns of tickets, oldest first, minutes in large digits, Ready per item and per ticket, Undo ready, tap-to-start sound. Cancelled items stay visible, struck through, until acknowledged |
| Manager approval | PIN plus required reason, showing exactly what will change |
| Bill search and detail | Read-only bill, Refund / Cancel, history of who and when |
| Cash day | Open, cash in/out, count by denomination, then show expected and difference, note required |
| Sales report | Date range, tabs for day, item, payment, staff; totals row; export |
| Menu, tables, staff, settings | Table editors with inline edit; sold-out switch reachable from billing |

Stage 1 hides print and eBill buttons rather than showing dead ones.

**Stage 2:** printer setup with test print, print-failed panel with retry, backup status and restore (typed confirmation), coupons list, coupon entry in Settle.
**Selling:** installer first run, license entry (warnings never block billing), update notice with "back up first".
**Stage 3:** my tasks (phone, camera capture), task builder and report, stock list with low-stock filter, recipe editor, purchases and supplier dues, waste entry.
**Stage 4:** expenses with bill photo, attendance, advances and salary, profit and loss as a statement table (no pie charts).
**Stage 5:** delivery board; AI helper as a plain question box returning tables with the source figures.

## 4. Keyboard and touch rules

- The whole bill, from item to settled, works without a mouse. Focus returns to item search after every add and every settle.
- Search accepts name or short code; `3*104` means three of item 104. Arrow keys move, Enter adds.
- Proposed keys: F2 new order, F4 tables, F6 hold, F8 KOT, F9 settle, Esc closes the top panel, `+`/`-` change quantity of the selected line. Test on the real keyboard; avoid F1, F5, F11, F12, which the browser or Windows may take.
- Run the counter in a Chrome or Edge app/kiosk window so shortcuts and screen space are predictable.
- Key hints are printed on the buttons. A scanner or fast typing must never trigger a money action.
- Settle needs F9 then Enter: two deliberate keys. The button locks while saving and sends one request ID, so a double press makes one bill.
- Touch: targets as in 2.3, 8px apart; nothing depends on hover, long-press, swipe or drag alone. Destructive buttons are never beside the main button.

## 5. Empty, error and offline states

"Offline" for this product means a device cannot reach the counter computer. Internet loss changes nothing.

| Case | Behaviour |
|---|---|
| Empty menu / tables | One line saying what is missing and one button: "Add item", "Import Excel", "Add table" |
| Empty cart, no KOTs, no sales | Short plain text. No illustrations |
| Loading | Keep the old data on screen; show a spinner only after 300ms; no shimmer screens |
| Phone or kitchen loses connection | Fixed banner "Not connected to counter. Orders are not being sent", last-updated time, send disabled, unsent lines kept on the device, auto-retry and refetch |
| Payments and cancels while disconnected | Blocked. Never queued for later |
| Save result unknown (timeout) | "Checking bill..." and ask the server by request ID before allowing a retry |
| Two devices on one table | Show what changed and who; reload the order; never silently overwrite |
| Item sold out while in cart | Flag the line before KOT |
| Printer failure (stage 2) | Bill stays saved; panel with Retry, which does not create a new bill |
| Validation | Message beside the field, saying how to fix it |
| App crash | Plain recovery screen with Reload; saved orders return from the server |

Errors stay until dismissed. Toasts are only for success and never carry anything the cashier must act on.

## 6. "Does not look AI-made" review checklist

Every screen must pass before it is shown to the owner.

- [ ] No gradients, glow, glass blur, or large soft shadows
- [ ] No emoji or text symbols used as icons; one icon set, one stroke width, 16 or 20px
- [ ] No card inside a card; lists are rows with dividers, not floating boxes
- [ ] No radius above 6px, no pill buttons
- [ ] No hero numbers or row of "stat cards" with icons on reports; use a table with totals
- [ ] No greetings, slogans, exclamation marks, or explanatory subtitles under headings
- [ ] Labels use the restaurant's own words (KOT, Settle, Due), checked with the cashier
- [ ] Colour appears only for status, selection, or the one main action per area
- [ ] Only the tokens in section 2; no one-off hex, size or spacing values
- [ ] Amounts line up to the paisa down a column
- [ ] Real dishes, real prices, long names and a 25-line order tested
- [ ] Empty, error, offline, loading, disabled and focus states designed
- [ ] At 1366×768 the Settle button and total are visible without scrolling
- [ ] No logo, artwork or exact colour scheme taken from another POS product

## 7. Design approval

1. Collect: logo, real menu with prices, table plan, counter screen size, phone models, 30 minutes watching a busy billing period, and a sample of current bills.
2. Build a clickable HTML prototype with dummy data for the stage 0 screens. It is thrown away or reused only as visuals.
3. Test on the real counter computer and one waiter phone, under kitchen and counter lighting.
4. The cashier performs set tasks without help: 3-item repeat order to kitchen (under 10s), add-on order, split payment, move table, remove a sent item, recover from a wrong tap, bill by keyboard only. Record time and mistakes.
5. Fix and repeat; expect two or three rounds. Owner and cashier each sign off a screenshot set with date and version.
6. After approval, changes go on a written list. Layout moves need a new cashier check.
7. 15-minute training test with someone who has not seen it (PLAN 5.2).

## 8. Accessibility

Target WCAG 2.2 AA.
- Visible 2px focus ring, logical tab order, focus trapped in dialogs and returned afterwards.
- Real buttons, tables and labels; status changes announced politely.
- Text survives 200% zoom; kitchen screen readable from 2 metres **[UNVERIFIED]**.
- Sound alerts always have a visual twin. No information by colour alone.

## 9. Risks and open conflicts

| Item | Issue | Proposal |
|---|---|---|
| Plain HTTP on the Wi-Fi (backend/infra) | Phones and kitchen screens opening an IP address are not a "secure context": no installable app or service worker, no screen wake lock, no `crypto.randomUUID`, no live camera API | Decide early: local HTTPS with a trusted certificate, or accept a plain web page (set device never to sleep, make IDs another way, take photos by file input) |
| Where the unsent cart lives (backend) | Local only is lost on power cut and invisible to other devices | Server holds the draft order with a version number; phones keep unsent lines when disconnected |
| Shared money code (backend/QA) | UI preview needs the main engine; PLAN also wants a second separate calculation | UI imports the main engine; the second one exists only in tests |
| "Late" thresholds | Demo uses 10 and 20 minutes | Make a setting |
| Printing (backend) | Browser print dialog is too slow at a counter; Tamil on thermal printers may need image printing **[UNVERIFIED]** | Server prints directly |
| Old phones or tablets | Modern CSS or JS may fail | List devices in stage 0, set build target, test them |
| Small counter screen | Three columns crowd below 1366px | Categories become a top strip |
| Hand-written components | More work than a ready kit | Small set (about 15), built once on React Aria |
| Fast-moving versions | Vite 8, TS 7 are recent | Pin, upgrade between stages only, never during the trial |

Sources: [npm registry](https://registry.npmjs.org/), [Tailwind compatibility](https://tailwindcss.com/docs/compatibility), [Plex font ranges](https://cdn.jsdelivr.net/npm/@fontsource-variable/ibm-plex-sans@5/index.css).
