# Backend design

> Early research notes, kept as background. [PLAN.md](../PLAN.md) and [TECH_PLAN.md](../TECH_PLAN.md) are the current plan and win where this differs.

Planning document, 11 December 2026. Follows `../PLAN.md` (referred to as PLAN). Nothing is built yet.

## 1. Stack

| Part | Choice | Why | Main alternative rejected |
|---|---|---|---|
| Runtime | Node.js 26 LTS (26.15.0 today), shipped inside our installer | Active LTS now, supported to April 2029. Node 24 is already in maintenance (ends April 2028). A product we sell should start on the longer line | Node 24: works, and this PC has 24.22.1, but a year less support |
| Language | TypeScript 7.0.x, strict mode, compiled before shipping | One language and shared types with the React screens | Check at project start that build and test tools work with TS 7 (not verified) |
| Web framework | Fastify 5.12 | Mature, small, good hooks for auth, request limits and logging | Express 5 (less built in); Hono (its strength is edge hosting, which we do not need) |
| Database | SQLite in WAL mode, one file | One PC, no database server to install or repair | PostgreSQL: a service to install and look after at every restaurant |
| SQLite driver | Built-in `node:sqlite` | No native add-on to compile, so installer and updates are simpler | `better-sqlite3` 13.2.0: proven, kept as the fallback |
| Migrations | Numbered plain `.sql` files and our own small runner | Triggers and constraints are hand-written SQL anyway | Drizzle or Knex migrations: another layer over the SQL that protects money |
| Validation | Zod 4.6 with `fastify-type-provider-zod` 7 | One schema checks requests and gives types to server and screens | TypeBox / JSON Schema: native to Fastify, less pleasant to share and extend |
| Real-time | Server-Sent Events (SSE) | Screens only need to receive. Browsers reconnect by themselves | WebSocket (`ws`): two-way channel we do not need |

**Is `node:sqlite` mature enough?** Yes, with care. On Node 24 and 26 it is marked 1.2 "release candidate", not yet "stable" (24 since v24.15.0). It has foreign keys, defensive mode, busy timeout and online backup. Our precautions:

- All driver calls go through one file (`db/driver.ts`), so switching to `better-sqlite3` is a small job.
- Node 26 deprecates the name `DatabaseSync` in favour of `Database`. The wrapper hides this.
- The docs show no transaction helper (last 3% of the page not read). We write our own.
- Busy timeout defaults to 0, so we set it.
- SQLite versions before 3.51.3 have a rare WAL corruption bug. This PC's Node has 3.53.4 and the v26 branch has 3.54.1. A start-up check refuses anything older than 3.51.3.

Connection settings: `journal_mode=WAL`, `synchronous=FULL` (NORMAL can lose the last bills in a power cut), `foreign_keys=ON`, `recursive_triggers=ON`, `busy_timeout=5000`. All tables are `STRICT`.

**Migrations:** the runner keeps `schema_migrations(version, checksum, applied_at)`. Order: verified backup, then each file in its own transaction, then `foreign_key_check` and `integrity_check`. No "down" scripts: a failed update restores the backup and the old program. A database newer than the program is refused. Updates are blocked while a cash day is open.

## 2. Module layout

```
server/src/
  main.ts            start-up checks, config, shutdown
  db/                driver.ts, tx.ts, migrate.ts, migrations/*.sql
  money/             pure functions: tax, discount, rounding, allocation (no I/O)
  modules/
    setup/ auth/ menu/ floor/ orders/ kitchen/
    billing/ payments/ customers/ cashday/ reports/
    audit/ printing/ backup/ license/
  realtime/          change log and SSE
  http/              server, auth hooks, errors, static files
shared/              Zod schemas and types used by server and screens
verify/              second, separate money calculation (PLAN 4.5)
```

Each module has `routes` (HTTP only), `service` (rules and transaction) and `repo` (SQL only). `verify/` must not import from `money/`. Later stages (stock, tasks, expenses, pay) are new modules and tables. `license/` is never called by billing, so it cannot stop a bill.

## 3. Database tables

Money columns end in `_paise` (integer). Rates are integer basis points (2.5% = 250). Times are UTC; `business_date` is stored separately.

| Group | Tables | Key rules |
|---|---|---|
| Setup | `restaurant`, `settings`, `tax_profiles`, `payment_types` | Single restaurant row; tax type and price mode have no default |
| People | `users`, `roles`, `role_permissions`, `devices`, `sessions` | PIN stored only as salted hash; users are disabled, never deleted |
| Menu | `categories`, `items`, `item_prices`, `addon_groups`, `addons`, `combos`, `kitchens` | Price history is kept; items are archived, never deleted |
| Floor | `areas`, `tables`, `order_tables` | Unique open row per table: one table cannot hold two open orders. One order may hold several tables (merge) |
| Orders | `orders`, `order_lines`, `order_line_addons`, `kots`, `kot_lines` | `orders.version`; line copies name and price at order time; lines sent to kitchen are voided with reason, not deleted |
| Billing | `number_series`, `bills`, `bill_lines`, `bill_taxes`, `bill_seals`, `bill_adjustments` | Unique `(series, fy, seq)`; bill copies all details, rates and restaurant header |
| Money | `payments`, `tips`, `customers`, `due_entries`, `coupons` (stage 2) | Add-only; corrections are new reversing rows |
| Cash | `cash_days`, `cash_movements`, `cash_counts` | At most one open day; a closed day cannot change |
| System | `audit_log`, `idempotency_keys`, `change_log`, `print_jobs`, `backups`, `schema_migrations` | See below |

An order line can be on only one live (not cancelled) bill, so a split bill cannot charge an item twice. Splitting by items makes several bills; splitting equally is one bill with several payments.

## 4. Keeping money correct

### Calculation and rounding

- Only `money/` does arithmetic. Integers only, with one `roundHalfUp(numerator, denominator)` function. No floating point percentages.
- Order: items and add-ons, discount, GST, round off.
- A bill discount is shared across lines by largest remainder, so lines always add up to the bill.
- GST is worked out once per rate on the bill total, not line by line. CGST and SGST are each rounded half up, so they are always equal.
- Prices that include GST (proposed, accountant to confirm): CGST = SGST = round(gross × 250 / 10500); taxable = gross − CGST − SGST. The customer's total never moves by a paisa.
- Round off to the nearest rupee (50 paise goes up) is its own signed field.
- Database `CHECK`: `total = taxable + cgst + sgst + round_off`. Tips are in their own table, outside the total.
- PLAN's worked example (₹265.00) is the first test case.

### Transactions and double clicks

- Every command that changes data runs in one `BEGIN IMMEDIATE ... COMMIT`. No `await`, printing or network call inside it. With one server process and a synchronous driver, writes happen one at a time.
- Each changing request carries an `Idempotency-Key`, created when the action starts (not on each click) and kept for retries. The key, request hash and reply are saved in the same transaction. A repeat returns the first reply; the same key with different content is refused.
- Second line of defence: the unique line-to-bill link, and a check that payments plus due never exceed the bill. This holds even if a screen is reloaded and makes a new key.

### Immutable bills, enforced in the database

- A bill is **frozen when it gets its number** (print bill, or Pay), not only when paid. A printed bill is already a document in the customer's hand.
- Insert order in one transaction: `bills`, `bill_lines`, `bill_taxes`, `bill_seals`. `bills.id` has a deferred foreign key to `bill_seals`, so an unsealed bill cannot be committed. The seal trigger rechecks that lines and taxes add up.
- Triggers reject `UPDATE` and `DELETE` on bills, seals, payments, adjustments and audit rows, and reject new lines or taxes once sealed. `recursive_triggers=ON` matters: without it `INSERT OR REPLACE` deletes rows without firing delete triggers.
- Cancel and refund are new `bill_adjustments` rows with reason, user and approving manager, plus reversing payment rows. Status (paid, part due, cancelled, refunded) is calculated, never written onto the bill.
- A refund after day close counts in today's cash day. The old day is not reopened.
- Payments plus due must equal the bill before the order closes.

### Gapless numbering

- `number_series(series, fy, last_seq)` is updated in the same transaction as the bill. A rollback also rolls back the number. No `AUTOINCREMENT` for bill numbers.
- Triggers require `seq = last_seq + 1` and let the counter only move up by one.
- Format `26-27/000001` (12 characters, within 16). New series each 1 April. Refund notes use their own series, `CN26-27/00001`.
- A cancelled bill keeps its number and appears in reports as cancelled.
- If the PC clock is earlier than the last saved bill, billing shows a warning, needs a manager, and logs it.

### Audit log

Written in the same transaction as the action: who, device, when, action, record, before, after, reason, approver. Covers discount, cancel, refund, reprint, price change, role and settings change, cash movement, login failure, restore. Each row holds a hash of the previous row; bills do the same. The latest hash is printed on the day report and stored with backups.

Honest limit: someone with Windows administrator access can alter the file and recompute hashes. The chain only shows tampering when compared with an outside copy.

### Day close

The three checks in PLAN 4.3 are SQL queries over add-only rows. Check 1 names each bill where `total − adjustments ≠ payments + due`. Closing stores the results.

## 5. API and real-time sync

JSON over HTTP under `/api/v1`. Writes are commands, not "save the whole order":

| Command | Examples |
|---|---|
| Order | `POST /orders`, `POST /orders/:id/lines`, `/send-kot`, `/void-line`, `/move`, `/merge` |
| Bill | `POST /orders/:id/bills`, `POST /bills/:id/payments`, `/cancel`, `/refund`, `/reprint` |
| Kitchen | `POST /kots/:id/ready` |
| Reads | `GET /menu`, `/floor`, `/kitchen/:id`, `/orders/:id`, `/reports/...` |
| Events | `GET /events` (SSE) |

Errors have a stable code and a plain message. The server calculates all totals and never trusts a total sent by a screen.

**Sync:** every change writes a `change_log` row (increasing `seq`) in the same transaction, and it is sent after commit. Events say what changed; screens then fetch fresh data. On reconnect the browser sends `Last-Event-ID` and receives what it missed. If that is too old, or the database was restored (new instance id), it reloads everything. A heartbeat every 15 seconds drives a clear "Not connected" banner on kitchen and waiter screens.

**Two people, one table:**

- Adding items is safe from two devices: both sets are appended.
- Move, merge, split, discount, void and bill must send the `version` they saw. If it changed, the server replies 409 and the screen reloads and asks again. No silent overwrite.
- Billing checks the version, so an item added a second earlier cannot be left off unnoticed.
- No table locking: a phone with a dead battery would hold the lock.
- Unsent drafts stay on the phone. Offline phones cannot send orders; the screen says so and does not queue them silently.

**Printing (stage 2):** the transaction only adds a `print_jobs` row. A worker prints after commit and retries. A printer fault never undoes a bill. Reprints are marked DUPLICATE and logged. Printer connection method is still to be chosen and tested.

## 6. Login, roles and LAN security

- **Device first:** a new phone or kitchen screen is paired by a one-time code or QR shown on the counter PC. It gets a long random token in an `HttpOnly`, `SameSite=Strict` cookie. Unpaired devices can do nothing. The owner can remove a device.
- **Then PIN:** 4 to 6 digits (6 for owner and manager), hashed with salted `scrypt` (built into Node). Short PINs are weak, so the real protection is limits: delays, then lockout after repeated failures, per user and per device.
- Sessions are server-side and can be revoked. Counter and phones lock after idle time. The kitchen screen uses a device-only login limited to kitchen actions.
- Roles: owner, manager, cashier, waiter, kitchen. Permissions are checked on the server for every request. Money rules are not permissions and cannot be switched off.
- Manager approval: manager enters PIN, which approves that one action on that one record once.
- First run: setup is possible only from the counter PC itself. A printed owner recovery code covers a forgotten PIN.
- Server checks `Host` and `Origin`, uses a strict content security policy, limits request size and rate, and accepts no outside origins. The installer opens the port on Windows "private" networks only. Never forward it to the internet.
- **Plain HTTP is the weak point.** Anyone on the same Wi-Fi who captures traffic could read PINs and tokens. HTTPS on a local address needs our certificate installed on every phone, against PLAN 6 "nothing special is installed". Proposal for stage 1: HTTP on a separate staff Wi-Fi with a strong password and no guests, stated in the user guide; offer HTTPS as an option before selling.
- The router should reserve a fixed address for the counter PC.

## 7. Backup and restore

- Use `node:sqlite` online `backup()` while the system runs. Never copy the live file, and never keep it inside a cloud-synced folder or network drive.
- When: day close, every few hours while open, before every update, and on demand. The pre-update backup is needed in stage 1, although PLAN puts backup in stage 2.
- Each copy is opened and checked (`integrity_check`, bill totals, number gaps), then written to the second location. Cloud and pen drive copies are encrypted (AES-256-GCM) with a recovery key the owner prints. Keep 14 daily and 12 monthly.
- Photos (stages 3 and 4) are files outside the database and are backed up too.
- A failed or old backup shows a warning on the counter screen.
- Restore: choose backup, verify, keep the current file aside, restore, new instance id, all devices re-sync, audit entry.
- **Restore can repeat bill numbers**, because bills printed after the backup are missing. So: (1) after each bill, append number, time and total to a small journal file in the second location; (2) restore reads it, or asks for the last printed number; (3) the counter moves past it through a logged restore-only step, and the missing bills are listed for the accountant. This is a real gap in the records and must not be hidden.
- A restore test on a second PC is part of "done" for stage 2.

## 8. Testing

Money functions: example tests and thousands of random bills, compared with `verify/`. Database: tests that try to update, delete and replace sealed rows. Kill the process during billing; repeat requests; two clients on one order; restore drill. A real power-cut test on the target PC, since some disks report writes as saved before they are.

## 9. Risks and open questions

| Item | Detail |
|---|---|
| Freeze point | PLAN says a *settled* bill cannot change. This design freezes at numbering. Fixing a wrong printed, unpaid bill then means cancel and reissue. Who may do that: cashier with a reason, or manager only? |
| HTTP on LAN | Accept for stage 1, or require HTTPS (and certificate set-up per device)? The frontend design must also know that some browser features, such as keeping the screen awake, need HTTPS |
| Refunds under GST | Whether cancel or refund needs a formal credit note, and how complimentary bills are numbered: accountant |
| Dates | Restaurants open past midnight: business day cut-off time, and which date and year a bill carries on 31 March night: accountant |
| GST rounding | Confirm the tax-inclusive split above, and CGST/SGST rounding: accountant |
| Quantities | Whole numbers only, or half portions and sale by weight? Assumed whole, with portions as separate items |
| Run as a service | Must start with Windows without a login and restart after a crash. Candidate: a service wrapper such as WinSW, or Task Scheduler. Not researched |
| PC health | Sleep, forced Windows updates, antivirus locking the database file: installer settings and guide |
| Stolen PC | The live database is not encrypted. Recommend Windows disk encryption |
| `node:sqlite` change | Release candidate may still change. Pin the exact Node version; upgrade only after tests |

**Not verified:** the CBIC Rule 46 page could not be fetched (certificate error), so numbering rules rest on PLAN's citation. TS 7 tool compatibility, printer libraries, Windows service wrappers and `scrypt` settings were not researched. Versions are from the npm registry and nodejs.org on 11 December 2026.

Sources: [Node releases](https://nodejs.org/en/about/previous-releases), [release schedule](https://github.com/nodejs/release), [node:sqlite 24](https://nodejs.org/docs/latest-v24.x/api/sqlite.html), [node:sqlite 26](https://nodejs.org/docs/latest-v26.x/api/sqlite.html), [SQLite WAL](https://sqlite.org/wal.html), [conflict clauses](https://sqlite.org/lang_conflict.html), [STRICT tables](https://sqlite.org/stricttables.html).
