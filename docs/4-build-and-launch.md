# 4. Build and launch

[Home](../README.md) · [Product](1-product.md) · [Money](2-money-rules.md) · [Technical](3-technical.md) · **Build and launch**

## 1. Order of work

| Step | Work | Finished when |
|---|---|---|
| 1 | Screen designs | You and your cashier approve |
| 2 | Money sign-off | The accountant signs the [money rules](2-money-rules.md) and examples |
| 3 | Technology and printer trial | The tools work together, your printers print from the service (if you use them), WhatsApp opens with a long bill, one phone accepts the certificate, the installer starts the service |
| 4 | Money engine, bill numbers, database protection | All money, crash and database tests pass |
| 5 | Menu, orders, billing, printing, WhatsApp | The cashier completes the task list within the speed targets |
| 6 | Cash closing, reports, backup, installer, update | Restore on a second computer works; a 200-bill sample day closes with zero difference |
| 7 | Review by a paid human developer | Serious findings fixed |
| 8 | Trial and go-live with 1A core | Seven matching days |
| 9 | 1A extras | Table and delivery tests pass; paid review of the money changes |
| 10 | Release 1B: phones and tablets | Two devices on one order lose or duplicate nothing; tried on your phones |
| 11 | Releases 2 to 5 | Same standard |

Design can start before the accountant replies. No money code starts before step 2.

## 2. Time

An estimate with **low confidence**, assuming regular working sessions and quick answers.

| Part | Estimate |
|---|---|
| Steps 1 and 2 | 1 to 2 weeks |
| Step 3 | A few days, once any printer is available |
| Steps 4 to 6 | 10 to 14 weeks |
| Step 7 | 1 to 2 weeks |
| Step 8 | 3 to 4 weeks |
| **Until you switch to 1A core** | **About 4 to 5 months** |
| 1A extras, after that, including its review | 4 to 6 weeks more |
| Release 1B, after that | 3 to 5 weeks more |

If everything is wanted before switching, expect 5 to 7 months. If 1A core runs late, Excel menu import moves to the extras first. Money rules, backup, restore, tests and the human review never move. The estimate is redone after four weeks of step 4. Releases 2 to 5 are estimated when they start. If you need billing sooner, use an existing product while we build.

## 3. Quality standard

A feature is finished only when **all** are true.

1. Its rule and expected behaviour were written first.
2. Money rules have tests that failed before the code was written.
3. Type check, lint and all tests pass on Windows. These run automatically before any change is merged.
4. Error, empty, busy and printer-failure cases were tried.
5. Someone other than its author reviewed it.
6. It was run for real in a browser, and on the printer if it prints.
7. It meets the speed targets.
8. No dead buttons, placeholder data, leftover code or unexplained "to do".
9. Every added library is needed, maintained and allowed by its license.
10. The user guide and change list are updated.

Before each release is installed, the owner runs a one-page check. Any later change to money, login or backup gets the paid human review again.

## 4. Tests

| Test | Proves |
|---|---|
| Every money rule and worked example | The sums are as agreed. The money code has every line and branch covered |
| Thousands of random bills and action sequences | Totals, numbers and drawer always agree |
| A second calculation written separately | A shared mistake is unlikely |
| Changing the formulas on purpose | The tests would notice |
| Database attacks | A locked bill cannot be changed or deleted |
| Killing the program mid-payment, and real power pulls | A bill is fully saved or absent |
| Double press, retry, refresh | One bill, one payment |
| Two devices on one order (1B) | Nothing silently overwritten |
| Disk full, database locked, laptop sleep | Clear message, nothing half saved |
| Backup and restore on another computer | Totals and last numbers match |
| Printer off, no paper, unplugged | Bill kept, staff told, nothing lost or doubled |
| Full cashier journeys, keyboard only | Real work can be done |
| Speed with a year of data | The [targets](3-technical.md#4-speed) are met |
| Restore by replaying the journal | Cancels, dues and cash movements come back correctly |
| Every request with the wrong role or from another page | Refused |
| Wrong PIN many times | Locked |
| Upgrade from the previous version with real data | Old bills and totals unchanged |
| A deliberately failed update | The old version and data return |
| Phone loses and regains Wi-Fi (1B) | Order sent once, or clearly not sent |
| A day left unclosed | Billing continues and both days reconcile |
| Token numbers | Never repeat in a business day; restart the next |
| Keyboard cash bill of 3 items | Under 10 seconds with the cashier |

**Fault levels**

| Level | Meaning | Rule |
|---|---|---|
| Critical | Wrong money, lost data, billing stopped, security hole | Fix at once; restarts the trial count |
| Major | Work blocked or records misleading | Fix before the release |
| Moderate | Slows or confuses staff | Plan into a coming release |
| Minor | Cosmetic | When convenient |

No release goes out with a critical or major fault open. A wrong money figure in a report is critical.

## 5. Who builds it

| Role | Works in |
|---|---|
| Lead (main Claude session): splits and joins work, checks, reports | `shared/` |
| Backend builder | `money/`, `server/` |
| Screen builder | `web/` |
| Tester | `tests/` |
| Money checker, who does not read `money/` | `verify/` |
| Reviewer | Reads only |

Each feature goes: rule, build with tests, review, check, your approval. Money work is done one feature at a time. Several AI helpers use your Claude plan faster. Code is kept in Git with a copy on GitHub, without keys or customer data.

## 6. Trial

For at least two weeks the old system gives **both** the customer bill and the kitchen ticket, so food is never cooked twice. A named person enters the same orders in ours; its bills are marked TRIAL and stay at the counter. Kitchen printing is rehearsed outside business hours.

**Every night compare old and new:**

- [ ] Number of bills, cancels and refunds
- [ ] Sales, discounts, taxable value, CGST, SGST, round off
- [ ] Cash, UPI, card, food court card or coupon, due, old dues collected, tips
- [ ] Counted cash against expected; UPI and card against the bank
- [ ] Item quantities
- [ ] Every difference explained bill by bill

You switch after seven days in a row with no unexplained difference, including a weekend. Any fault of ours restarts the count.

## 7. Going live

1. Start with a fresh database. Carry over menu, tables (if used), staff and permissions; no trial bills.
2. Check every price against the current menu.
3. Enter each unpaid due as an opening balance, with the old bill number.
4. Keep the old system readable for as long as the accountant says.
5. Train each cashier and practise cancel, refund, printer failure and power cut.
6. Switch at the start of a quiet business day.
7. If something goes badly wrong, return to the old system, using written steps that say which system holds which bills.

## 8. Support

Name the maintainer **before money code starts (step 4)**.

| Need | Who |
|---|---|
| Restart, printer paper, restore, paper fallback | A trained person at the shop, with a one-page guide |
| Faults in the software | A named person: you with Claude, or a hired developer. A Claude session is not on call |
| Check before go-live | A paid human developer reviews money, database protection, backup and login, because AI builders and reviewers can share a blind spot |
| Spares | A spare laptop or PC, paper order pad, spare printer if possible |

Before selling, buyers need a way to reach you and a response time you can keep.

## 9. Risks

| Risk | Response |
|---|---|
| Too much to build | Strict releases; nothing from a later one starts early |
| No one to maintain it | Decide before the build; keep the code simple |
| Printer does not work | Test it before building |
| Tax rule is wrong | Accountant signs the rules and examples |
| Laptop fails during business | Spare computer, restore guide, paper pad |
| Staff avoid it | Cashier approves the design; training |
| Too slow on a cheap phone | Speed targets tested before release |
| Buyers find faults we did not | Sell only after your own shop has run it |

## 10. What we need from you

| Item | Needed before | Suggestion |
|---|---|---|
| Menu, logo, sample bill, current software (table layout if dine-in) | Step 1 | |
| Which extras (tables, delivery, apps) are needed on day one | Step 1 | None |
| Laptop screen size | Step 1 | |
| Different prices for parcel, AC hall or delivery app | Step 1 | App price only |
| Accountant's answers and signature | Step 4 | |
| Printer models, or no printer | Step 3 | Two 80 mm thermal |
| Do you sell through Swiggy or Zomato | Step 1 | Record outside the system until 1A extras |
| Maintainer, and a developer for the review | Step 4 | |
| Backup drive and two take-home pen drives | Step 8 | |
| Who enters orders during the trial | Step 8 | A second person at the counter |
| Wi-Fi router, phones or tablets | Step 10 (one phone at step 3) | |
| Product name and license model | Release 3 | |

The food court may require its own billing system. Ask the management before step 1.

## 11. Costs

Building starts with no purchase apart from your Claude plan. Hardware you do not already own comes extra. Before selling, unconfirmed estimates: code signing certificate about US$220 a year, installer license from about US$140, a few dollars a month for update hosting.

## 12. Not yet proven

- Tax rates and report layout, until the accountant confirms.
- Printing on real printers.
- Whether the chosen versions work together.
- Speed targets.
- HTTPS setup on real phones.
- WhatsApp with a long bill.
- Time estimate and AI cost.
