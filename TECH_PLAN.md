# Technical Plan

Version 2, 11 December 2026. **How** we build. [PLAN.md](PLAN.md) says what we build and holds the money rules and releases.

Research notes: [backend](tech/backend.md) · [screens](tech/frontend.md) · [testing](tech/testing.md) · [printing and delivery](tech/platform.md). They are background. Where they differ from this file or PLAN.md (stage numbers, Tamil, network setup, when features arrive), these two files win.

## 1. Shape of the system

**Release 1A:** everything runs on the counter laptop or PC. The server accepts connections **from that computer only**.

```
Counter PC (Windows)
  Windows service: server + database + print queue + backup
      |-- billing screen (Edge, same PC)
      |-- receipt and kitchen printers, optional (USB or network)
      |-- second drive (backup) + a copy off the premises
```

**Release 1B** opens it to tablets and waiter phones over the shop's own router, using HTTPS with a certificate installed once on each device. We do not send staff PINs over plain HTTP. A laptop must be set not to sleep while billing is open. Kitchen screens follow in release 2.

The WhatsApp bill opens a click-to-chat link in WhatsApp on the laptop. No messaging API or key is used.

## 2. Technology

| Part | Choice | Reason |
|---|---|---|
| Language | TypeScript 6, strict | Lint tools do not yet support 7 |
| Server | Node.js 26 LTS, bundled; Fastify | Long support period |
| Database | SQLite (WAL, full sync) with the `better-sqlite3` driver, behind one file | No database server. A proven driver for money records; Node's own is still a release candidate |
| Validation | Zod, shared by server and screens | One definition |
| Screens | React 19, Vite, React Aria, plain CSS | Keyboard and touch quality, no template look |
| Icons, font | Lucide, IBM Plex Sans, bundled | Offline |
| Live updates | Server-Sent Events | One-way updates are enough |
| Printing | Print queue; ticket drawn as an image, sent as ESC/POS | Same result across brands |
| Tests | Vitest, fast-check, Playwright, Stryker | See section 6 |
| Running | Windows service; Inno Setup installer | Starts without login |

Versions were read from the package registry on 11 December 2026 and have not been tried together.

## 3. Structure

```
shared/   types and validation
money/    pure calculation, no database or network
server/   modules: setup, auth, menu, orders, billing, payments, cashday, reports, printing, backup, audit
web/      screens
verify/   second money calculation; may not import money/
tests/
installer/
```

Each server module separates the web request, the business rule and the database query. Billing never calls the license, backup, printing or AI parts directly.

## 4. Data safety rules

- One action, one database transaction. No printing or network call inside it.
- Every changing request carries a unique request ID, so a repeat returns the first result.
- Bill, lines, tax and number are written together; database triggers refuse later change or deletion.
- Payments, corrections and audit entries are only ever added.
- The day summary shows a checksum of the records **entered** during that day, also stored in the take-home copy, so a later correction marked against an old day does not break it. A full tamper-evident chain arrives in release 3.
- Database changes are numbered, checked, and preceded by a verified backup.
- A program that finds a database newer than it supports, an old SQLite or a failed integrity check refuses to start and says what to do.
- The second calculation runs in tests and again at day close; a difference flags the day and changes nothing.

## 5. Security

- PINs stored only as salted hashes; delays and lockout after wrong tries.
- Roles checked on the server for every request, not by hiding buttons.
- Even on one PC, the server checks where a request comes from (Host, Origin, anti-forgery token), so another web page open on that PC cannot use it.
- The screen locks when idle; a manager can end any session. A printed owner recovery code covers a forgotten PIN.
- Manager approval covers one action on one record, once.
- Data folder readable only by the service and administrators; Windows disk encryption recommended.
- Backups encrypted; the owner keeps a printed recovery key.
- Release 1B: device pairing at the counter, HTTPS, staff-only network, never exposed to the internet.
- Logs hold no names, phone numbers, PINs or request contents.
- Limit: a person with Windows administrator access can still tamper. Keep that password private.

## 6. Engineering standard: what "done" means

A feature is finished only when **all** are true. This is the guard against slop.

1. Its rule and expected behaviour were written first.
2. Money rules have tests that failed before the code was written.
3. Type check, lint and all tests pass on Windows.
4. Error, empty, busy and printer-failure cases work and were tried.
5. Someone other than its author reviewed it.
6. It was run for real in a browser, and on the printer if it prints.
7. No dead buttons, placeholder data, commented-out code or unexplained "to do".
8. Every added library is needed, maintained and has an allowed license.
9. The user guide and change list are updated.

**Test levels**

| Level | Proves |
|---|---|
| Unit and worked examples | Each money rule |
| Random bills and action sequences | Totals, numbers and drawer stay consistent |
| Second calculation | A shared mistake is unlikely |
| Database | Locked bills cannot be changed |
| Crash and power | A bill is fully saved or absent |
| Full journeys | Cashier tasks work by keyboard |
| Real hardware | Printing, drawer, power pull, restore on a second PC |
| Mutation | The money tests notice a changed formula |

**Automatic checks:** every change runs type check, lint and tests on Windows before it can be merged. The money engine needs every line and branch covered.

**Release gate:** no open fault that causes wrong money, lost data, stopped billing or a security hole.

**Performance targets** with one year of data on the real PC: item added in under 0.2 seconds, bill saved in under 1 second, system ready within 2 minutes of a restart.

## 7. Backup, restore and update

**Copies**

- Database copy to a second drive within a minute of billing activity, at day close and before updates.
- A **journal** on the second drive records, in order and encrypted, **every money or status change** as it happens: bills (lines, tax, amounts), cancels, credit notes, payments and reversals, dues and collections, write-offs, cash in and out, delivery hand-overs, app orders, day opening with opening cash, day closing, and the customer details that dues and GSTIN bills need. Restore replays it (PLAN.md 4.2).
- If the second drive is missing or full, billing continues, a warning stays on screen, and the missing entries are written when it returns.
- **Off the premises:** at day close the screen asks for the second pen drive, writes an encrypted copy, and the owner takes it home. Cloud upload can be added later.
- Every copy is opened and checked. A warning shows if no off-premises copy succeeded for 24 hours.

**What can be lost:** if the counter disk dies and the second drive survives, about a minute of work. After fire or theft, everything since the last take-home copy, up to a day, to be re-entered from whatever printed or WhatsApp copies exist.

Setup is not complete until a test restore with the printed recovery key succeeds. A restore on the spare PC is tried before the trial and monthly after.

**Update (release 1, manual)**

1. Only after day close. Take and verify a backup.
2. Install the new version beside the old and run the database change.
3. Billing stays closed until a health check passes.
4. If it fails: return to the old version **and** restore the pre-update backup. No bills can have been made in between.
5. Once billing has opened on the new version, the old database is never restored; problems are fixed with a further update. Database changes only add things.

Automatic switch-back arrives in release 3.

## 8. AI helper (release 2)

- Owner and manager only. **Read only.**
- The AI picks from fixed report functions. Our code calculates every figure; the answer shows the table and date range it used.
- No customer names, phones or individual salaries are sent.
- The service is a setting and the key is entered by the owner in Settings. Claude or an open-source model can be connected. No shared or copied keys.
- Without internet or a key, the panel says it is unavailable. Nothing else is affected.
- A monthly spending limit applies.
- Test: a fixed question set where every figure must equal the report and every request to change data is refused.
- Estimated cost at 20 questions a day: about US$19 a month with Claude Opus 5.5, US$10 with Sonnet 5.5, under US$1 with Haiku 5.5. An estimate until measured (prices cached 3 November 2026).

## 9. How the team works

| Role | Works in |
|---|---|
| Lead (main Claude session): splits and joins work, verifies, reports | `shared/` |
| Backend builder | `money/`, `server/` |
| Screen builder | `web/` |
| Tester | `tests/` |
| Money checker, who does not read `money/` | `verify/` |
| Reviewer | Reads only |

Order for each feature: rule, agreed data exchange, build with tests, review, lead verifies, you accept. Money work goes one feature at a time. Only work that does not overlap runs in parallel. Several helpers use your Claude plan faster.

Code is kept in Git from the first day, with a copy on GitHub. No keys or customer data go into it.

## 10. Order of work

| Step | Work | Passes when |
|---|---|---|
| 0a | Screen designs | You and your cashier approve |
| 0b | Money rules | Accountant signs PLAN.md section 4 and the examples |
| 0c | Technology and printer trial | Chosen versions work together; receipt and kitchen ticket print on your printers, if you use them; WhatsApp opens with a long bill; installer starts a service |
| 1a | Money engine, numbering, database safety | All money, crash and database tests pass |
| 1b | Menu, orders, billing screens, printing | Cashier completes the task list |
| 1c | Cash closing, reports, backup, installer, update | Restore on a second PC works; a 200-bill sample day closes with zero difference |
| 1d | Paid human developer review of money, database protection, backup, login | Serious findings fixed |
| Trial | PLAN.md section 6 | Seven matching days |
| 1B | Tablets and waiter phones | Two devices on one table cannot lose or duplicate items; tried on your real phones |
| 2 to 5 | PLAN.md releases | Same standard as above |

Screen design can start before the accountant replies. No money code starts before 0b.

## 11. Tools and costs

Available now: code tools, browser testing, Git, Node.js 24. To download when building starts, after asking you: Node.js 26, code packages, the test browser, installer and service tools. No other connectors are needed.

Before selling, estimates not confirmed: signing certificate about US$220 a year, installer license from about US$140, a few dollars a month for update hosting.

## 12. Not yet proven

- Tax rates and report layout: secondary sources, accountant to confirm.
- Printing on your printers.
- Whether the chosen versions work together, including `better-sqlite3` on Node 26.
- HTTPS setup on your phones.
- WhatsApp opening with a long bill on your laptop.
- Time estimate and AI cost.
