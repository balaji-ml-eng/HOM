# Testing plan

> Early research notes, kept as background. [PLAN.md](../PLAN.md) and [TECH_PLAN.md](../TECH_PLAN.md) are the current plan and win where this differs. **Exception:** the worked examples in section 3 are part of the money rules.

Version 1, 11 December 2026. Planning only. Companion to PLAN.md section 4.

## 1. Gaps in the money rules (decide before coding)

**History only.** These gaps were resolved in PLAN.md section 4, which is the rule. Where a "Proposed" entry differs from PLAN.md, PLAN.md wins.

### Critical: can give a wrong total, wrong books or a duplicate bill number

| # | Gap | Proposed rule |
|---|---|---|
| G1 | Prices that include GST have no formula. Working backwards and then rounding gives ₹280.01 on a ₹280 bill. | CGST = SGST = round(amount × half rate ÷ (100 + full rate)). Taxable = amount − CGST − SGST. |
| G2 | Rounding level not stated: per line or per bill; 5% then halved, or 2.5% twice. | Per bill and per tax rate. CGST and SGST each calculated on the same taxable amount. (A) |
| G3 | Check 1 "bills = payments + dues" breaks with tips, old dues paid today, refunds, cancels and change given. | Check each bill: total − credit notes = payments − refunds + due. Date every payment. Tips and tendered cash are separate fields. |
| G4 | Refunds are undefined: partial, after day close, of round off, of tips, of due bills. | A refund is a numbered credit note linked to the bill, dated the day made. It never exceeds the bill. The last refund returns the exact remainder. (A) |
| G5 | Restoring a backup can issue numbers already printed. | After restore, ask for the last printed number and start a new series or continue above it. Record the skipped numbers. (A) |
| G6 | When is a bill number given? A printed unpaid bill may then be changed. | Number at first final print or settle, in the same transaction. Changing it cancels that number and issues a new one. |
| G7 | Day past midnight, and 31 March night. | Store the legal date and time of issue and a separate business day. The financial-year series follows the legal date. Reports show both. (A) |
| G8 | Wrong PC clock or time zone puts bills in the wrong day or year. | Server clock only, fixed India time. Block billing, with a manager override, if the clock is before the last bill. Warn on a jump over 24 hours. |
| G9 | Split bill: separate bills or one bill paid in parts? Three bills of ₹30 collect ₹96; one bill collects ₹95. | "Split payment" keeps one bill. "Split bill" splits items before numbering. Splitting one item needs a stated paise rule. |
| G10 | Trial runs two billing systems, so two sets of legal bills for the same sales. | Only the old system gives bills to customers. New prints say TRIAL, use a TRIAL series, and are cleared before go-live. (A) |

### Important

| # | Gap | Proposed rule |
|---|---|---|
| G11 | Discount: item or bill level, stacking with coupons, percent rounding, flat amount on tax-included prices, more than the bill. | Item discounts, then coupon, then bill discount. Each rounded half up to a paisa. Flat amounts come off the shown price. Never below zero. |
| G12 | Bill discount and tax are not split across lines. Item reports and part refunds will drift. | Allocate by largest remainder, ties to the earlier line, and store it on each line. |
| G13 | One tax rate per bill is assumed. Some items may carry another rate or be outside GST (for example liquor). | Each item has a tax class. The bill groups by class. (A) |
| G14 | Delivery, packing and container charges are missing. By section 15(2)(c) they form part of taxable value. | Charge lines, taxed with the food. (A) on rate. |
| G15 | Round off: direction at 50 paise, negative amounts, split payments. JavaScript Math.round(-241.5) gives -241. | Half up on the positive amount, then apply the sign. Round the bill total only, never each payment. |
| G16 | Tips by UPI or card, and tips paid out in cash, are missing from the drawer formula. | Payment = bill part + tip part. Tip payout is a cash-out type. |
| G17 | Wrong payment type tapped, or UPI never arrived, on a settled bill. | Audited payment correction (reverse and re-enter). The bill is unchanged. |
| G18 | Composition and not registered: "include GST" setting and tax lines make no sense. | Hide both. Composition prints "Bill of Supply" with the required words at the top. |
| G19 | Tax type, rate or price changes while a table is open, or mid-year. | Price fixed when ordered, tax at bill issue. Scheme change only at a day boundary, with a new series. (A) |
| G20 | Cancel versus refund versus void is not defined. Does a cancelled number count as a bill? | Number is kept, shown as cancelled and reported. Which cases need a credit note: (A). |
| G21 | Complimentary and zero bills; quantity such as half plate or by weight. | Zero bill still gets a record and reason. Line = round(price × quantity). (A) on numbering. |
| G22 | Cash held by a delivery person, and drawer shifts between cashiers. | "With rider" is its own state, not drawer cash. Close per shift and per day. |
| G23 | "Due" needs a customer, part collection order and write-off. Advances for bookings are absent. | Customer required, oldest due first, audited write-off. Advances stay out of stage 1. (A) |
| G24 | Check 3 sign is unclear. UPI and card are never matched to the bank. | Difference = counted − expected (negative means short). Daily UPI and card totals against the statement. |
| G25 | Bill contents: business customer GSTIN, item/service code, address for unregistered buyers at ₹50,000 or more. | Add the fields. (A) on which codes are needed. |
| G26 | Sales through delivery apps typed in by hand may be taxed twice. | Separate order source, excluded from own tax. (A) |
| G27 | Menu import from Excel can carry decimal errors (19.99 × 100 = 1998.9999999999998). | Parse as text into paise. Reject more than two decimals. |

### Legal points: what was checked

- Read in official consolidated text, [CGST Rules (dated 2020)](https://cbic-gst.gov.in/pdf/01012020-CGST-Rules-2017-Part-A-Rules.pdf) and [CGST Act (dated 2022)](https://cbic-gst.gov.in/pdf/CGST-Act-2017-amended-01012022.pdf). Later amendments were **not** checked.
  - Rules 46(b) and 49(b): consecutive, at most 16 characters, letters, numbers, "-" and "/", unique in a financial year. Several series allowed.
  - Rule 5(1)(f) and section 10(4): composition wording on the bill of supply; no tax collected.
  - Rule 56(8): electronic records need a log of every entry edited or deleted. Section 36: keep records 72 months (counted from the annual return due date).
  - Section 15(3)(a): a discount at or before supply is left out of value only if recorded on the invoice.
  - Section 170: rounds sums payable under the Act to the rupee. It does **not** clearly say how to round CGST and SGST on each bill.
- Secondary sources only, **not verified**: 5% without input credit, 18% for [specified premises](https://taxguru.in/goods-and-service-tax/faqs-restaurant-service-supplied-specified-premises.html); credit note [reporting limit of 30 November](https://taxinformation.cbic.gov.in/content/html/tax_repository/gst/acts/2017_CGST_act/active/chapter7/section34_v1.00.html) (page not opened); no automatic service charge ([Delhi High Court, March 2025](https://www.business-standard.com/india-news/delhi-hc-bans-mandatory-service-charges-calls-it-unfair-trade-practice-125032800820_1.html), appeal status unknown). The PIB link in PLAN.md refused our fetch.
- Not checked at all: G13 rates, G20, G21, G26, item code requirement.

## 2. Test levels and tools

Versions seen on the npm registry on 11 December 2026. Nothing was installed or tried.

| Level | Tool | What it covers | When |
|---|---|---|---|
| Types and lint | TypeScript strict; money as a branded integer type | No mixing rupees and paise | Every save |
| Unit | [Vitest](https://registry.npmjs.org/vitest/latest) 5.1.2 | Money engine, numbering, business day | Every change |
| Property | [fast-check](https://registry.npmjs.org/fast-check/latest) 4.11.0 with @fast-check/vitest 0.6.2 | Random bills and action sequences | Every change |
| Database and API | Vitest on a real SQLite file, not in memory | Transactions, constraints, roles, migrations | Every change |
| Screen parts | Testing Library 16.3.3 (React 18 or 19) | Amount display, keyboard flow, disabled buttons | Every change |
| End to end | [Playwright](https://registry.npmjs.org/@playwright/test/latest) 1.66.0, with @axe-core/playwright 4.14.1 | Full journeys, two devices, accessibility | Before merge |
| Mutation | [Stryker](https://registry.npmjs.org/@stryker-mutator/core/latest) 10.1.1 with its Vitest runner | Proves money tests would catch a changed formula | Before release |
| Manual | Real PC, printer, phone | Power pull, printing, rush-hour use | Per stage |

- Database: better-sqlite3 13.x or built-in node:sqlite (still "release candidate" in [Node 24](https://nodejs.org/docs/latest-v24.x/api/sqlite.html)). This PC has Node 24.22.1 with SQLite 3.53.4.
- A startup test must fail if SQLite is older than 3.51.3, which fixed a [rare WAL corruption bug](https://www.sqlite.org/wal.html).
- Code must take the clock as an input. Playwright's [clock control](https://playwright.dev/docs/clock) changes only the browser, not the server.
- Tests run on Windows, the same as the counter. No test uses the live database or real customer data.

## 3. Money test cases

Regular 5%, GST added, round to rupee, unless stated. Amounts in ₹. These follow PLAN.md section 4; the accountant signs this table before coding.

| ID | Input | Expected |
|---|---|---|
| M1 | PLAN example: 2 × 30 + 220, 10% off | Taxable 252.00; CGST 6.30; SGST 6.30; round +0.40; pay 265.00 |
| M2 | One item 10.20 (half paisa) | CGST 0.26; SGST 0.26 (not 0.25 + 0.26); 10.72; round +0.28; pay 11.00 |
| M3 | Three lines of 10.20 | Tax on 30.60 = 0.77 + 0.77 (per line would give 0.78); 32.14; round −0.14; pay 32.00 |
| M4 | 280.00, flat 50.00 off | Taxable 230.00; 5.75 + 5.75; 241.50; round +0.50; pay 242.00 |
| M5 | 33.35, 10% off (3.335 rounds to 3.34) | Taxable 30.01; 0.75 + 0.75; 31.51; round +0.49; pay 32.00 |
| M6 | Prices include GST: 280.00 | CGST 6.67; SGST 6.67; taxable 266.66; pay 280.00 |
| M7 | Prices include GST: 280.00, 10% off | 252.00 = taxable 240.00 + 6.00 + 6.00 |
| M8 | Prices include GST: 100.00 | CGST 2.38; SGST 2.38; taxable 95.24 |
| M9 | 200.00 at 5% and 100.00 at 18% (test rate), 30.00 off | Taxable 180.00 and 90.00; tax 4.50 + 4.50 and 8.10 + 8.10; 295.20; round −0.20; pay 295.00 |
| M10 | Three lines of 100.00, 100.00 off | Line values 66.66, 66.67, 66.67; taxable 200.00; pay 210.00 |
| M11 | One item 30.00, three separate bills, against one bill of three | 31.50 pays 32.00 each, 96.00 in all; one bill 94.50 pays 95.00 |
| M12 | Pay 265.00 in three equal parts | 88.34 + 88.33 + 88.33; any other sum is rejected |
| M13 | M1 on composition, or not registered | No GST lines; pay 252.00 |
| M14 | M1 at 18% | 22.68 + 22.68; 297.36; round −0.36; pay 297.00 |
| M15 | M1 with round off "none" | Pay 264.60 |
| M16 | M1, refund the 220 dish | Credit note: taxable 198.00; 4.95 + 4.95; round +0.10; refund 208.00. Remaining 56.70 shows as 57.00 |
| M17 | M16, then refund the rest | Refund 57.00; total refunded 265.00; a further refund is rejected |
| M18 | Bill 265.00, UPI 300.00 with tip | Sale paid 265.00; tip 35.00; sales report unchanged by the tip |
| M19 | Bill 265.00: cash 100.00, UPI 100.00, due 65.00; due paid in cash next day | Day 1: 265 = 200 + 65. Day 2: sales 0.00, old dues cash 65.00 |
| M20 | Drawer: open 2000, sales 265, tips 35, old dues 65, put in 500, paid out 300, refunds 57 | Expected 2508.00; counted 2500.00; difference −8.00, note required |
| M21 | 100% complimentary | Pay 0.00; reason and who recorded; no negative round off |
| M22 | Prices include GST: 2 × 30 + 220; credit the 220 dish, then the rest | First note 220.00 (taxable 209.52; 5.24 + 5.24). Second 60.00 (taxable 57.14; 1.43 + 1.43). Sum equals 280.00 |
| M23 | M9 bill (295.00); credit the 18% item, then the rest | First note 106.00 (taxable 90.00; 8.10 + 8.10; round -0.20). Second 189.00 (taxable 180.00; 4.50 + 4.50; round 0.00) |
| M24 | M1 bill: 200.00 paid, 65.00 due; refund 208.00 | Due 65.00 cleared first; 143.00 returned |
| M25 | 265.00 recorded as cash, really UPI, found after that day closed | That day: cash −265.00, UPI +265.00, its shortage explained. Today's expected cash unchanged |
| M26 | Printed unpaid bill 265.00 cancelled, replacement 265.00 paid cash | Day sales 265.00 once; drawer +265.00; cancelled number listed; day closes |
| M27 | One line, quantity 3, value 100.00 after discount, GST added 5%; bill 105.00; credit one at a time | Note 1: 33.33 + 0.83 + 0.83, round +0.01, 35.00. Note 2: 33.34 + 0.84 + 0.84, round −0.02, 35.00. Note 3: 33.33 + 0.83 + 0.83, round +0.01, 35.00 |
| M28 | Food 200.00, delivery charge 40.00, 10% bill discount, GST added 5%; then credit everything | Discount 20.00 on food only; taxable 220.00; 5.50 + 5.50; pay 231.00. Credit note 231.00, same components |
| M29 | Item A 200.00 with 10% item discount, item B 100.00, then 10% bill discount, GST added 5% | A 180.00, bill discount 28.00; A 162.00, B 90.00; taxable 252.00; 6.30 + 6.30; round +0.40; pay 265.00 |
| M30 | Try to cancel a paid bill after its business day closed | Refused; only a credit note is offered; that day's sales unchanged |

Boundary cases to add: bills at 23:59:59, 00:00 and the business-day cut-off; 31 March 23:59 and 1 April 00:00; 29 February 2028; bill number at the series maximum (16 characters pass, 17 refused at setup); clock set back one day and forward one year; rate changed while a table is open.

## 4. Property-based tests

Generate bills with 1 to 200 lines, add-ons, quantities, prices from 0 to very large, all tax types, both price modes, all discount kinds. Run 1,000 per change and 100,000 nightly. Save every failing seed as a fixed test. These must always hold:

- Every stored amount is a safe whole number of paise; nothing is negative except round off and difference.
- Total = taxable + CGST + SGST + round off. CGST equals SGST.
- Round off on a bill is from −0.49 to +0.50, and on a single credit note from −0.99 to +0.99. Line allocations add exactly to bill discount and bill tax.
- Reordering lines never changes the total. A bigger discount never raises the total.
- Any order of part refunds adds up to the original and never exceeds it.

Also generate **action sequences** (add, discount, send, print, split, merge, pay, refund, cancel, close day, restart). After every step: numbers unique and consecutive per series, each bill passes the checks in PLAN.md 4.5, drawer formula matches the payment records, settled bills are byte-for-byte unchanged, and every sensitive action has an audit entry.

## 5. Independent second calculation

- Written from the agreed rules only, by a different author (or separate AI session) who has not read the main code. It imports nothing from it.
- Uses whole-number fractions (BigInt) and its own rounding, so a shared habit cannot hide an error.
- Runs in the property tests, and at day close recalculates every bill from the stored lines and rates. Any 1 paisa difference flags the day; it never edits a bill.
- Both can share one wrong rule. So the accountant also works every example in section 3 by hand.

## 6. Crash, concurrency and data safety

| Test | Pass condition |
|---|---|
| Force-kill the server at random points during settle, refund, day close; 1,000 runs | Bill fully saved or absent; no number gap; database integrity check passes |
| Real power pull on the counter PC without UPS, 20 times | Same, and no bill that showed "Paid" is lost (needs synchronous=FULL; process kill cannot prove this) |
| Pay pressed twice, request retried after timeout, page refreshed | One bill, one payment (request ID stored uniquely) |
| Two devices edit one table; one settles while another adds an item | Second action refused with a clear message; no silent overwrite |
| 10 devices settling together | Numbers unique and consecutive; no "database busy" shown to staff |
| Wi-Fi drops after send; reconnect | Kitchen ticket arrives once |
| Disk full; database locked by antivirus; Windows restart or sleep mid-service | Clear error, nothing half saved, recovers on restart |
| Backup taken during billing, restored on a second PC | Totals and last numbers match after journal replay (PLAN.md 4.2). Never copy the live database file alone |
| Upgrade from every released version with a full database | Old bills, totals and reports identical; failed upgrade rolls back |
| Edit or delete a settled bill by API, or directly through the app's database layer | Refused (database triggers, not only screen rules) |

## 7. UI tests

- Journeys: setup, dine-in, takeaway, delivery, split, merge, due, refund, reprint, day close.
- Keyboard-only billing. Roles: a cashier cannot cancel or refund, also by calling the server directly.
- Screen total, stored total, printed total and report total are equal for the same bill.
- Sizes: counter screen, kitchen screen, phone; light and dark; long dish names, 200-line bill, ₹10,00,000 amounts, Tamil text.
- Empty, error and offline screens. Screenshot comparison on the same Windows machine only.
- Speed: repeat order of 3 items under 10 seconds, timed with the cashier, with one year of data loaded.

## 8. Printer tests

- Automated: compare the produced ESC/POS bytes and a text preview against approved samples for 58 mm and 80 mm. A virtual printer such as [escpos-emulator](https://www.pkgstats.com/pkg:escpos-emulator) is optional; its upkeep is unchecked.
- On the real printer: alignment, long names, cut, ₹ sign (print "Rs." if the printer lacks it), Tamil printed as image, logo, 100 tickets in a row.
- Faults: off, unplugged, paper out, cover open, wrong printer chosen. The bill stays saved, staff are told, reprint works, kitchen tickets are never silently lost or doubled.
- Required text: title (Tax Invoice or Bill of Supply), GSTIN, number, date, tax lines, composition words, DUPLICATE on reprint, TRIAL during the trial.

## 9. Release gates

See TECH_PLAN.md sections 6 and 10 and PLAN.md releases. No release has an open S1 or S2 fault.

## 10. Parallel-run checklist

Before: menu and prices checked line by line; tax type, price mode, round off and day cut-off match the old system or the difference is written down; PC clock correct; UPS and backup working; TRIAL printing on; staff know which system gives the customer bill.

Every night, record old, new and difference for:

- [ ] Number of bills, and number cancelled or refunded
- [ ] Gross sales, discounts, taxable value, CGST, SGST, round off, total
- [ ] Cash, UPI, card, due, old dues collected, tips
- [ ] Counted drawer cash against expected; UPI and card against the bank or app statement
- [ ] Item quantities (catches two errors that cancel out)
- [ ] Every difference matched bill by bill, with a cause: typing, setting, old system, or our bug

A day passes only if all differences are zero or fully explained by typing or old-system errors. Any bug of ours resets the seven-day count. The seven days must include a weekend. Extend beyond two weeks if the count is not reached.

## 11. Bug severity

| Level | Meaning | Examples | Rule |
|---|---|---|---|
| S1 Critical | Wrong money, lost data, billing stopped, security hole | 1 paisa wrong; duplicate number; lost bill; cashier can refund | Stop release; fix at once; resets trial count |
| S2 Major | Work blocked or records misleading, workaround exists | Kitchen ticket missing; report wrong while bills are right; restore needs help | Fix before the stage ends. A wrong money figure in a report is S1 |
| S3 Moderate | Slows staff or confuses | Awkward keyboard order; poor error message | Plan into a coming release |
| S4 Minor | Cosmetic | Spacing, wording | When convenient |

Every S1 and S2 fix starts with a test that fails first. Existing wrong bills are never edited in place; they are corrected by cancel or credit note, with the affected bills listed for the owner and accountant.
