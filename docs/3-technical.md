# 3. Technical

[Home](../README.md) · [Product](1-product.md) · [Money](2-money-rules.md) · **Technical** · [Build and launch](4-build-and-launch.md)

## 1. Shape of the system

```
Counter laptop (Windows)
  Windows service:  server + database + print queue + backup
      |-- billing screen (Edge, same laptop)
      |-- receipt and kitchen printers, optional (USB or network)
      |-- backup drive, plus a copy taken home
      |-- WhatsApp on the laptop (needs internet)
      |-- Release 1B: tablets and phones over the shop's own Wi-Fi
```

- All data lives on the laptop. Billing needs no internet.
- Phones and tablets open the same web app in their browser. There is no separate phone app to publish or update.
- In release 1A the server accepts connections from the laptop only.
- The laptop is set not to sleep while billing is open. Windows restarts are kept outside shop hours, the billing screen opens by itself at login, and a second billing window shows a warning.

## 2. Technology

| Part | Choice | Why |
|---|---|---|
| Language | TypeScript 6, strict | One language for server and screens. Lint tools do not yet support 7 |
| Server | Node.js 26 LTS, packed inside the installer; Fastify 5 | Light, fast, long support |
| Database | SQLite (WAL, full sync) with `better-sqlite3` 13 | One file, no database server, proven driver |
| Input checking | Zod 4 | One definition shared by server and screens |
| Screens | React 19, built with Vite 8 | One app for laptop and phone |
| Navigation and data | TanStack Router and Query; Zustand for screen state | Cached data feels instant |
| Screen parts | React Aria Components, plain CSS | Good keyboard and touch, no template look |
| Icons and font | Lucide, IBM Plex Sans, packed in | Work offline |
| Live updates | Server-Sent Events | Screens only need to receive |
| Printing | ESC/POS; ticket drawn as an image with `@napi-rs/canvas` | Same result across brands |
| Logs | pino | Small and fast |
| Running | Windows service (WinSW), Inno Setup installer | Starts with Windows, no login needed |
| Tests | Vitest, fast-check, Playwright, Stryker | Sums, random bills, screens, test strength |

Versions were read from the package registry on 11 December 2026. They have not been tried together; the technology trial does that first.

## 3. Code structure

```
shared/     types and input rules
money/      pure calculation, no database or network
server/     setup, auth, menu, orders, billing, payments, cashday,
            reports, printing, backup, audit
web/        screens (counter and phone are loaded separately)
verify/     second money calculation; may not import money/
tests/
installer/
```

Each server module keeps the web request, the business rule and the database query apart. Billing never waits for license, backup, printing or AI.

## 4. Speed

These are **targets, not yet measured**. A release that misses them is not finished.

**Devices to test on:** laptop with Windows 11, 8 GB memory and SSD; Android phone or tablet with 4 GB memory and an up-to-date Chrome. iPhones are not yet considered.

| Action, with one year of data (about 75,000 bills) | Laptop | Phone or tablet |
|---|---|---|
| Tap an item, it appears in the order | 0.1 s | 0.1 s |
| Search the menu | 0.1 s | 0.1 s |
| Open the app | 2 s | 3 s first time, 1.5 s after |
| Save a bill and payment | 0.5 s | not done on phones |
| Send an order to the kitchen | 0.5 s | 1 s on shop Wi-Fi |
| Another screen shows the change | 2 s | 2 s |
| Printing starts | 2 s | 2 s |
| Day report / month report | 2 s / 5 s | not done on phones |
| Unlock with PIN / find an old bill | 1 s / 1 s | 1 s / not done on phones |
| Cashier makes a 3-item cash bill, keyboard only | 10 s | not done on phones |
| Ready after restarting the laptop | 2 minutes | |

**How we get there**

| Rule | Effect |
|---|---|
| The menu is loaded once and searched on the device | No waiting while typing |
| The screen reacts to a tap at once, but shows "Paid" only after the laptop has saved it | Fast without lying about money |
| Phones load only the ordering screens (limit 250 KB compressed code; counter 500 KB) | Quick on cheap phones |
| The phone keeps the app files and reloads only after an update | Fast reopening |
| Reports, backups and day-close checks run in a separate worker with its own read-only connection | A long report never freezes billing |
| Printing, journal and backup happen after the bill is saved | A slow printer or pen drive does not slow the cashier |
| Short database transactions and indexes on searched fields | Stays fast as data grows |
| Long lists draw only the visible rows; no heavy animation or chart libraries | Smooth on weak devices |
| Live updates send only what changed | Little Wi-Fi traffic |

**How we check:** an automatic speed test with a year of sample data on every release, then timing on your real laptop and a low-cost phone. If image printing proves slow, English kitchen tickets switch to the printer's own text.

## 5. Data safety

- One action, one database transaction. No printing or network call inside it.
- Every change request carries a unique ID, so a repeat returns the first result.
- Bill, lines, tax and number are written together. The database itself refuses later change or deletion.
- Payments, corrections and audit entries are only ever added.
- The day summary shows a checksum of the records entered that day, also stored in the take-home copy. A full tamper-evident chain arrives in release 3.
- Database changes are numbered, checked and preceded by a verified backup.
- The program refuses to start on a database newer than it supports, an SQLite older than 3.51.3 or a failed integrity check, and says what to do.
- The second money calculation also runs at day close. A difference flags the day and changes nothing.

## 6. Security

- PINs: 4 digits for cashiers, 6 for managers and owner. Stored only as salted hashes. Five wrong tries lock for 5 minutes.
- The service runs as a limited Windows account, not the all-powerful system account. The firewall allows only the private network.
- The server checks the role on every request. Hiding a button is not security.
- Manager approval covers one action on one record, once.
- The server accepts requests only from its own address (Host and Origin allow-list), so another web page on the laptop cannot use it.
- The screen locks after 5 idle minutes. A manager can end any session. A printed recovery code covers a forgotten owner PIN.
- The data folder is readable only by the service and administrators. Windows disk encryption is recommended.
- Logs hold no names, phone numbers, PINs or request contents.
- A customer's number is stored only if given. The owner can remove it from the customer record; what must stay on old bills is confirmed with the accountant, and data protection duties with a lawyer.
- Limit: a person with Windows administrator access can still tamper. Keep that password private.

## 7. Phones and tablets (release 1B)

- Each device is paired once at the counter, then staff sign in with a PIN. The owner can remove a device.
- Shop-owned devices only. The connection is HTTPS, using a certificate authority made for that shop, limited to the laptop's address, with its private key deleted after use.
- Installing it is manual and Android shows a warning. Renewal means installing again; the steps are written down. One real phone is tried in the technology trial.
- A service worker keeps the app on the device, and unsent orders are stored on it (IndexedDB). After an update the laptop refuses the old app, which reloads without losing the unsent order.
- The router gives the laptop a fixed address. The counter shows a QR code to open it.
- Never opened to the internet.
- Two people may add to one table; both sets are kept. Move, void and bill are refused if the order changed meanwhile.
- A phone with no connection keeps its unsent items and never pretends they were sent.

## 8. Printing and WhatsApp

- Printing runs from a queue. A dead printer never blocks or undoes a bill. A failed kitchen ticket raises a clear alert.
- The receipt can carry a UPI QR with the amount. It does not prove payment.
- USB printers are installed for all users, and the service sends raw ESC/POS jobs through the Windows print queue (using `koffi`). Network printers use port 9100.
- The cash drawer opens through the printer by the same path; a manual opening needs permission and is recorded.
- The technology trial prints from the service with nobody logged in.
- WhatsApp Desktop is needed. The billing screen opens a `whatsapp://send` link with the number (+91 added) and the bill text; Edge is told once to always allow it. No messaging API or key is used.
- The text length limit is found in the technology trial. We can record only that the button was pressed. The cashier presses send, then returns to billing.

## 9. Backup, restore and update

**Copies**

- A full database copy to the backup drive every 30 minutes during business, at day close and before updates.
- Kept: all of today's copies, 90 daily copies, and monthly copies for the legal period (accountant). One bad copy cannot overwrite the good ones.
- A **journal** on the same drive records every money or status change, queued in the same save as the change, then written encrypted and in order: bills, cancels, credit notes, payments and reversals, dues and collections, write-offs, cash in and out, delivery hand-overs, app orders, day open and close, and the customer details these need.
- If the drive is missing or full, billing continues, a warning stays, and the missing entries are written when it returns.
- At day close an encrypted copy goes to a pen drive that the owner takes home. Two pen drives are used in turn. A warning shows if none succeeded for 24 hours.
- Every copy is opened and checked. Backups are encrypted; the owner keeps a printed recovery key. Without it a backup cannot be opened elsewhere. The laptop's own copy of the key is protected by Windows.

**What can be lost:** if only the laptop disk dies, about a minute of work. After fire or theft, up to a day, re-entered from whatever printed or WhatsApp copies exist.

Setup is not complete until a test restore works. A restore on a spare computer is tried before the trial and monthly after.

**Update (manual until release 3)**

1. Only after day close. Take and verify a backup.
2. Install the new version beside the old one and update the database.
3. Billing stays closed until a health check passes.
4. If it fails, return to the old version **and** restore that backup.
5. Once billing has opened on the new version, the old database is never restored. Database changes only add things.

## 10. AI helper (release 2)

- For owner and manager only, and **read only**.
- The AI picks from fixed reports. Our code calculates every figure, and the answer shows the dates and table used.
- No customer names, phone numbers or individual salaries are sent.
- The owner enters their own key in Settings. Claude or an open-source model can be connected. No shared or copied keys.
- Without internet or a key it is unavailable; nothing else is affected. A monthly spending limit applies.
- Tested with fixed questions: every figure must equal the report, and every request to change data is refused.
- Estimated cost at 20 questions a day: about US$19 a month with Claude Opus 5.5, US$10 with Sonnet 5.5, under US$1 with Haiku 5.5 (prices cached 3 November 2026).

## 11. License (release 3)

A signed file checked without internet. It never stops billing. Suggested model: use forever, pay yearly for updates and support. Libraries must have permissive licenses; no code is copied from other billing products.
