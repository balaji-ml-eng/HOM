# Product Plan: Restaurant Software

Version 2, 11 December 2026. First user: House of Madurai, Bangalore. The product name is not chosen yet.

This file says **what** we build and the **money rules**. [TECH_PLAN.md](TECH_PLAN.md) says **how**. Each fact is written in one file only. If an older document disagrees with these two, these two win.

No development starts until you approve both.

## 1. Goal and promises

A restaurant system that we own, can sell, and can trust with money.

| Promise | How we will know |
|---|---|
| Money is correct | Every rupee traces to a bill, payment, refund or cash entry. Tests in section 6 pass |
| Billing never stops | Works without internet. A printer, backup, license or AI fault cannot block a bill |
| Professional and fast | Cashier approves the screens. Speed targets in section 8 are met |
| Safe data | After a PC failure, a spare PC is billing again within 30 minutes with the latest backup |

No software can be promised free of all mistakes. We reduce the risk with rules, tests and a trial, and we keep a fallback.

## 2. Releases

Each release is complete and usable before the next starts. Nothing half-built is shipped, and no button is shown that does not work.

Release 1 has two parts. **1A** is built and tried first, so billing is not delayed. **1B** follows it.

### Release 1A: the counter (first trial)

One counter laptop or PC. Receipt and kitchen printers are recommended but optional. Without a printer, the bill goes by WhatsApp and the kitchen is told by token.

| Area | Included |
|---|---|
| Setup | Restaurant details, tax type, price mode, tables, staff, payment types |
| Menu | Categories, items, simple add-ons, veg or non-veg, short codes, sold-out switch, Excel import |
| Orders | Dine-in with table view, move table, move items between tables, takeaway with token, own delivery with address and delivery person, delivery-app orders (4.6) |
| Billing | Discount, complimentary, hold, tips, part payment (cash, UPI, card), due, business customer name and GSTIN, cash drawer opening |
| Corrections | Cancel, refund, reprint marked DUPLICATE |
| Kitchen | Printed kitchen ticket with cooking notes, cancellation tickets, ticket reprint |
| Printing | Receipt and kitchen ticket, English |
| Cash | Opening cash, cash in and out, delivery cash hand-over, closing count, day summary on screen and printed if there is a printer. One drawer per day |
| Reports | Sales, items, payments, discounts and cancels, dues, **GST report**, Excel export |
| WhatsApp bill | Optional. See 4.7 |
| Trial mode | Separate series, every printout marked TRIAL, WhatsApp sending off |
| Safety | Staff PIN and roles, audit log, backup and restore, installer, safe update |

### Release 1B: tablets and waiter phones

- Take and add to orders from a tablet or phone, and send them to the kitchen.
- The laptop stays the only place data is saved. Devices connect over the shop's own Wi-Fi router, not the food court or guest Wi-Fi.
- Each device is added once at the counter, with a secure connection and staff PIN.
- Bills, payments, refunds and day closing stay on the laptop.
- If Wi-Fi drops, the device keeps its unsent order and says clearly that it was not sent.
- A kitchen printer is needed for phone orders to reach the kitchen by themselves.

### Release 2: more

Kitchen screen with wait-time colours, several kitchen printers, merge tables, split bill by items, combos, coupons, AI helper.

### Release 3: ready to sell

License key, guided first-time setup for a stranger, user guide, support terms, signed installer, automatic update with switch-back, tamper-evident audit chain, dark mode.

### Release 4: operations

Staff tasks (assign, repeat, checklist, instructions, photo proof, report), ingredients and recipes, automatic stock reduction, suppliers and purchase bills, waste with money lost.

### Release 5: business

Expenses, shifts, attendance, advances and salary, profit and loss, delivery tracking.

### Decided for later or left out

| Item | Decision |
|---|---|
| Swiggy and Zomato | Release 1 takes their orders by hand (4.6). Automatic connection needs their partner approval, which we have not checked. Decide after the trial |
| QR ordering, online ordering site, reservations, loyalty, multi-branch, card machine connection | Not planned. Each needs its own plan |
| Automatic UPI payment check (a payment company's QR for each bill) | A later release, after billing has proved correct. Needs a business account with the company, internet and possibly fees. Not estimated |
| Automatic WhatsApp sending, WhatsApp reminders, SMS bills | Later, paid services |

## 3. Settings a restaurant can change

| Setting | Choices | Starts as |
|---|---|---|
| Details | Name, logo, address, phone, GSTIN, FSSAI number, UPI ID, bill footer | Empty |
| Tax type | Regular 5%, composition, hotel 18%, not registered | Must be chosen |
| Menu prices | Include GST, or GST added (hidden for composition and unregistered) | Must be chosen |
| Round off | Nearest rupee, or none | Nearest rupee |
| Business day ends at | A time of day | 4:00 am |
| Printers | None, or 58 or 80 mm, USB or network | 80 mm |
| Bill series prefix | Short letters, checked to fit 16 characters | Chosen at setup |
| Charge tax class | Tax class for delivery and packing charges (A) | Same as food |
| Delivery and packing charge | Fixed amount per order, editable on the order | Zero |
| Order types | Dine-in, takeaway, delivery | All on |
| Permissions | Who may discount, and the cashier's discount limit | Manager approves all discounts |
| Language | English. Kannada or others can be added later | English |

A change affects new bills only. Tax type can change only between business days and starts a new bill series. Money safety rules are not settings.

## 4. Money rules

Marked **(A)** means your accountant must confirm it before it is coded.

### 4.1 Calculation

1. Money is stored as whole paise. No decimal arithmetic. Menu import reads prices as text and rejects more than two decimals.
2. A line is price × quantity, including add-ons. Quantities are whole numbers; half portions are separate items.
3. Discounts apply in this order: item, then coupon, then bill. A percent is taken on the food lines as they stand after the earlier discounts. A flat amount comes off the price as shown on the menu. Each rounds half up to a paisa. No line or total goes below zero. Discounts do not apply to delivery or packing charges.
4. A coupon or bill discount is shared across lines by value. Leftover paise go to the largest remainders; ties go to the lower item code, then the earlier line, with charge lines after all item lines. Lines add up exactly.
5. Each item and charge has a tax class. Tax is calculated once per class on the bill. For item reports, each class's tax is shared across its lines the same way as in rule 4. (A)
6. **GST added:** CGST = SGST = half rate × taxable, each rounded half up. (A)
7. **GST included:** CGST = SGST = amount × half rate ÷ (100 + full rate), rounded half up. Taxable = amount − CGST − SGST, so the customer's price never moves. (A)
8. Delivery and packing charges are separate lines with the charge tax class from Settings. (A)
9. Round off applies to a document total, 50 paise upward, shown on its own line.
10. Tips are separate and never counted as sales.
11. Composition prints "Bill of Supply" with the required wording and no tax lines. Unregistered shows no tax. (A)
12. We never add a service charge automatically.
13. Each bill stores its own prices, rates and restaurant details, so later changes cannot alter it. Price is fixed when ordered; tax rate when the bill is made.
14. A business customer's name and GSTIN are captured before the bill gets its number. A large bill to an unregistered buyer may need name and address (the limit is to be confirmed). (A)

**Example (GST added):** 2 × ₹30 + 1 × ₹220 = ₹280. Discount 10% ₹28. Taxable ₹252. CGST ₹6.30, SGST ₹6.30. Total ₹264.60, round off +₹0.40, **pay ₹265**.

The worked examples in [testing.md](tech/testing.md) section 3 are part of these rules. The accountant signs them.

### 4.2 Bill numbers and locking

1. A bill gets its number when it is printed or paid, in the same save. From then on it is locked.
2. Food ordered after the bill is printed goes on a **second bill**. No cancellation is needed.
3. Numbers are consecutive per series, restart each financial year and are at most 16 characters. Credit notes have their own series.
4. At go-live our series uses a **new prefix**, so it cannot collide with numbers your old system issued this year. (A)
5. The financial year follows the actual date of issue. Reports also show the business day. (A)
6. If the PC clock is earlier than the last bill, or more than 24 hours after it, a manager must confirm the date shown before any bill is numbered. This is recorded.
7. After a restore, every bill, payment and credit note issued since the backup is recovered from the journal under its **original number**. If the journal is also lost, each is typed back from the printed or WhatsApp copy as a "recovered" document. Without a printer, many bills may have no outside copy, so the take-home backup matters more. A number with no copy anywhere is listed with the reason. Billing resumes only after the last bill and credit note numbers are confirmed. (A)

### 4.3 Corrections

| Situation | Action | Who |
|---|---|---|
| Change before the kitchen ticket | Edit freely | Cashier |
| Cancel food already sent | Reason; cancellation ticket prints | Manager |
| Wrong bill, printed but unpaid | Cancel it (number kept) and issue a new one with the same food | Manager |
| Money to return | Numbered credit note linked to the bill | Manager |
| Wrong payment type recorded | Reversing and new entries; bill unchanged (see below) | Manager |
| Due that will not be paid | Write-off with reason | Owner |
| Complimentary | Zero bill with reason (A) | Manager |

**Wrong payment type.** If the day is still open, the drawer figure changes with the correction. If the day is already closed, only that day's totals by payment type are corrected, with a note against that day. No cash moves, so today's drawer is not touched.

**When a bill may be cancelled.** Only while its business day is open. After that day closes, the only correction is a credit note, so past sales and GST never change silently. Cancelling also clears any recorded due or delivery-person amount. (A)

**Cancelling a bill that has money on it.** The money must first be returned (recorded) or moved to the replacement bill. Moving it does not change the drawer. A cancelled bill ends with zero money against it.

**Credit note amounts** (A)

1. A credit note is for items, charges and quantities. A refund of a loose amount is not offered in release 1.
2. Start from each line's stored value **after** discounts. Never apply a discount again.
3. For part of a quantity, the value credited so far is line value × quantity credited so far ÷ line quantity, rounded half up.
4. Calculate tax per class and round off on everything credited so far, using 4.1 rules 6, 7 and 9. Then subtract earlier notes, component by component.
5. When the whole bill is credited, the notes equal the original exactly. A single note's round off can be anywhere from −0.99 to +0.99.
6. A refund first reduces any amount still due, and only the rest is paid back.

Nothing is deleted. Every one of these is recorded with who, when and why.

### 4.4 Bill states, payments and dues

| State | Meaning |
|---|---|
| Open order | No number yet |
| Unpaid | Numbered, waiting for payment |
| With delivery person | Handed out for cash collection; cleared by a hand-over entry |
| Due | Recorded against a named customer |
| Paid | Fully received |
| Cancelled | Number kept, no money against it |

Delivery-app orders have their own states: accepted, handed over, cancelled.

- Split **payment** keeps one bill with several payments. Split **bill** divides items before any number is given.
- Collections settle a customer's oldest due first.
- A due carried over from your old system is an opening balance (customer, amount, old bill number). Collecting it adds to the drawer, not to sales.
- UPI is confirmed by the cashier; a QR code on the bill does not prove payment.

### 4.5 Day closing

The day cannot close while any order is open, any bill is unpaid or any app order is only accepted: each must be paid, recorded as due, handed over or cancelled. Cash still with a delivery person may carry over only as a recorded amount, approved by a manager.

1. **For every bill that is not cancelled:** total − credit notes = money received − money returned + recorded due + recorded with delivery person + written off. Every cancelled bill must have money received − money returned = zero. Any bill that fails is named.
2. **Drawer:** opening + all cash received today (bills, tips, old dues, delivery hand-overs) + cash put in − all cash paid out (including tips paid out) − all cash returned = expected cash. Each movement is counted once.
3. **Difference:** counted − expected. Negative means short. Any difference needs a note.
4. UPI and card totals are shown for matching against the bank or app statement.

### 4.6 Delivery-app orders

- Entered as their own order type: app name, app order number, items. A menu item may have a separate app price.
- A kitchen ticket prints. **No bill from our series** is issued, and nothing enters the drawer.
- Their value is the app prices as entered. Their report shows that value and, using your price mode, the taxable value without GST. (A)
- They are not added to your payable GST because the app pays it. The app's payout and commission are matched outside this system in release 1. (A)

### 4.7 WhatsApp bill

- After a bill has its number, the cashier types the customer's mobile number and presses WhatsApp. The shop's WhatsApp opens with the bill written as text, and the cashier presses send.
- The system cannot know whether it was sent or received, so it records only that WhatsApp was opened.
- A resend is marked DUPLICATE. Sending never changes the bill or the payment.
- The number is optional. It is used for the bill only, not offers, unless the customer agrees.
- It needs internet and a logged-in WhatsApp. Without them billing carries on.
- A customer who asks for paper gets it if a printer is set up.
- Whether a text message is enough as a GST bill must be confirmed. (A)

## 5. Reports for your accountant

Exportable to Excel for a chosen month:

- Sales by tax rate: taxable value, CGST, SGST, round off, total
- Bills to GST-registered customers, listed one by one with their GSTIN
- Credit notes
- Summary by service code (restaurant service is commonly 996331) (A)
- Bill series used: first number, last number, count and cancelled
- Delivery-app sales, grouped by app

This gives the accountant the figures for GST returns. It does not file anything. The table layout is checked against the current GST portal with the accountant before release. (A)

## 6. How we prove the money is right

- A test for every rule in section 4, plus every worked example in testing.md.
- Thousands of random bills and random sequences of actions.
- A second calculation written separately, which must match to the paisa.
- Power cut, double press and restore tests.
- Trial: at least two weeks beside your current billing. The old system gives **both** the customer bill and the kitchen ticket, so food is never cooked twice. A named person enters the same orders in ours. Its bills are marked TRIAL and stay at the counter. Kitchen printing is rehearsed outside service hours. Totals are compared nightly. You switch after seven days in a row with no unexplained difference, including a weekend.

## 7. Going live

1. Start with a fresh database. Carry over menu, tables, staff and permissions from the trial; no trial bills.
2. Check every price against the current menu.
3. Enter each unpaid due as an opening balance, with the old bill number.
4. Old bills stay in the old system; keep it readable for the years your accountant says.
5. Train each cashier and practise: cancel, refund, printer failure, power cut.
6. Switch at the start of a business day, not a weekend rush.
7. If something goes badly wrong, go back to the old system and enter nothing twice: the written steps say which system holds which bills.

## 8. Design

| We will | We will not |
|---|---|
| Use one brand colour plus neutrals | Use gradients or glow |
| Use colour to mean something | Decorate with colour |
| Use one icon set | Use emoji as icons |
| Show many items in tight, aligned rows | Fill screens with large cards and space |
| Right-align amounts with equal-width digits | Let figures jump |
| Use short real words: KOT, Settle, Due | Add slogans or greetings |
| Design empty, error, busy and offline states | Design only the perfect case |

**Targets:** a repeat order of 3 items sent to the kitchen in under 10 seconds; billing fully by keyboard; a new cashier makes a bill after 15 minutes of training.

**Approval:** I design the billing screen, table view, payment window, manager approval, day closing, app order, delivery cash hand-over, credit note, WhatsApp send and restore with recovered entries. The waiter phone and tablet screens are approved before release 1B. You and your cashier try them on the real counter computer. We change them until you approve. Details are in [frontend.md](tech/frontend.md).

## 9. Support: who fixes it

This is a decision for you.

Name the maintainer **before the build starts**.

| Need | Who |
|---|---|
| Restart, printer paper, restore from backup, paper fallback | A trained person at the restaurant, with a one-page guide |
| Faults in the software | **A named person**: you with Claude, or a hired developer. A Claude session is not on call and does not watch your restaurant |
| Check before go-live | A **paid human developer** reviews the money code, database protection, backup and login. All builders and reviewers here are AI, which can share the same blind spot |
| Spare equipment | A spare printer if possible, a spare PC or laptop, paper order pads |

Before selling to others, you need a way for them to reach you and a promise on response time that you can keep.

## 10. Risks

| Risk | Response |
|---|---|
| Scope too large for one builder | Releases are strict; nothing from a later release starts early |
| No developer to maintain it | Decide section 9 before the build; keep the code simple and documented |
| Printer does not work | Test it before release 1 is built |
| Tax rule is wrong | Accountant signs section 4 and the examples |
| Counter PC fails at dinner | Spare PC, restore guide, paper pads |
| Staff avoid it | Cashier approves design; training and practice |
| Buyers find bugs we did not | Sell only after your own restaurant has run it |

## 11. Rough time

My estimate, with **low confidence**, assuming regular working sessions and quick answers from you:

| Step | Estimate |
|---|---|
| Screen design and money sign-off | 1 to 2 weeks |
| Printer and technology trial | A few days, once the printer is available |
| Release 1A | 10 to 14 weeks |
| Human developer review and fixes | 1 to 2 weeks |
| Trial, including fixes | 3 to 4 weeks |
| **Total until you switch** | **About 4 to 5 months** |
| Release 1B, after that | 3 to 5 more weeks |

The estimate has little slack, and waiting for your accountant or developer adds to it. **If release 1A runs late**, these move to release 2, in this order: delivery-app entry (record those sales outside meanwhile), moving items between tables, Excel menu import. Money rules, backup, restore, tests and the human review never move.

Releases 2 to 5 are not estimated; each gets an estimate before it starts. I will re-estimate release 1 after the technology trial. If you need billing sooner than this, keep or buy an existing product while we build.

## 12. Decisions needed from you

| Decision | Needed before | Proposed |
|---|---|---|
| Approve screens | Release 1 build | |
| Accountant signs money rules | Money code | |
| Printer models, or no printer | Technology trial | Two 80 mm thermal |
| Current billing software, and menu | Design | |
| Do you sell through Swiggy or Zomato | Release 1 build | Record by hand |
| Who maintains the software, and a developer for the review | Release 1 build | |
| Different prices for AC hall, parcel or app | Design | App price only |
| A second drive, and a second pen drive to take home | Trial | |
| Who enters orders into ours during the trial | Trial | A second staff member at the counter |
| Own Wi-Fi router, and which phones or tablets | Release 1B | |
| Product name and license model | Release 3 | Use forever, pay yearly for updates |
