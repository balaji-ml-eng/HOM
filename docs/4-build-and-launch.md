# 4. Build and launch

[Home](../README.md) · [Product](1-product.md) · [Money](2-money-rules.md) · [Technical](3-technical.md) · **Build and launch**

## 1. Order of work

| Step | Work | Finished when |
|---|---|---|
| 1 | Screen designs | You and your cashier approve |
| 2 | Money sign-off | The accountant signs the [money rules](2-money-rules.md) and examples |
| 3 | Technology and printer trial | The tools work together, your printers print (if you use them), WhatsApp opens with a long bill, the installer starts the service |
| 4 | Money engine, bill numbers, database protection | All money, crash and database tests pass |
| 5 | Menu, orders, billing, printing, WhatsApp | The cashier completes the task list within the speed targets |
| 6 | Cash closing, reports, backup, installer, update | Restore on a second computer works; a 200-bill sample day closes with zero difference |
| 7 | Review by a paid human developer | Serious findings fixed |
| 8 | Trial and go-live | Seven matching days |
| 9 | Release 1B: phones and tablets | Two devices on one table lose or duplicate nothing; tried on your phones |
| 10 | Releases 2 to 5 | Same standard |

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
| **Until you switch** | **About 4 to 5 months** |
| Release 1B, after that | 3 to 5 weeks more |

If release 1A runs late, these move to release 2, in this order: delivery-app entry, moving items between tables, Excel menu import. Money rules, backup, restore, tests and the human review never move. Releases 2 to 5 are estimated when they start. If you need billing sooner, use an existing product while we build.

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
| Two devices on one table (1B) | Nothing silently overwritten |
| Disk full, database locked, laptop sleep | Clear message, nothing half saved |
| Backup and restore on another computer | Totals and last numbers match |
| Printer off, no paper, unplugged | Bill kept, staff told, nothing lost or doubled |
| Full cashier journeys, keyboard only | Real work can be done |
| Speed with a year of data | The [targets](3-technical.md#4-speed) are met |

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
- [ ] Cash, UPI, card, due, old dues collected, tips
- [ ] Counted cash against expected; UPI and card against the bank
- [ ] Item quantities
- [ ] Every difference explained bill by bill

You switch after seven days in a row with no unexplained difference, including a weekend. Any fault of ours restarts the count.

## 7. Going live

1. Start with a fresh database. Carry over menu, tables, staff and permissions; no trial bills.
2. Check every price against the current menu.
3. Enter each unpaid due as an opening balance, with the old bill number.
4. Keep the old system readable for as long as the accountant says.
5. Train each cashier and practise cancel, refund, printer failure and power cut.
6. Switch at the start of a quiet business day.
7. If something goes badly wrong, return to the old system, using written steps that say which system holds which bills.

## 8. Support

Name the maintainer **before the build starts**.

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
| Menu, logo, table layout, sample bill, current software | Step 1 | |
| Laptop screen size | Step 1 | |
| Different prices for parcel, AC hall or delivery app | Step 1 | App price only |
| Accountant's answers and signature | Step 4 | |
| Printer models, or no printer | Step 3 | Two 80 mm thermal |
| Do you sell through Swiggy or Zomato | Step 4 | Type those orders in |
| Maintainer, and a developer for the review | Step 4 | |
| Backup drive and a second pen drive | Step 8 | |
| Who enters orders during the trial | Step 8 | A second person at the counter |
| Wi-Fi router, phones or tablets | Step 9 | |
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

The plan was scored by an independent AI reviewer, mostly 8 out of 10, **before** the WhatsApp, phone, speed and restructuring changes.
