# 2. Money rules

[Home](../README.md) · [Product](1-product.md) · **Money** · [Technical](3-technical.md) · [Build and launch](4-build-and-launch.md)

These rules are fixed. No restaurant can switch them off. **(A)** means the accountant must confirm it before it is coded.

## 1. Calculation

1. Money is stored as whole paise. No decimal arithmetic. Menu import reads prices as text and rejects more than two decimals.
2. A line is price × quantity, including add-ons. Quantities are whole numbers; half portions are separate items.
3. Discounts apply in this order: item, then coupon (release 2), then bill. A flat item discount is for the whole line, not each piece. A percent is taken on the food lines as they stand after the earlier discounts. A flat amount comes off the price as shown on the menu. Each rounds half up to a paisa. No line or total goes below zero. Discounts do not apply to delivery or packing charges.
4. A coupon or bill discount is shared across lines by value. Leftover paise go to the largest remainders; ties go to the lower item code, then the earlier line, with charge lines after all item lines. Lines add up exactly.
5. Each item and charge has a tax class, and an add-on takes its item's class. An item sold at a printed price (MRP), such as bottled water, can be marked **price includes GST** even when the shop adds GST on top, so the customer never pays above MRP. Tax is calculated once per class and price mode on the bill. For item reports, each class's tax is shared across its lines the same way as in rule 4. (A)
6. **GST added:** CGST = SGST = half rate × taxable, each rounded half up. (A)
7. **GST included:** CGST = SGST = amount × half rate ÷ (100 + full rate), rounded half up. Taxable = amount − CGST − SGST, so the customer's price never moves. (A)
8. Delivery and packing charges are separate lines with the charge tax class from Settings, and follow the shop's price mode. (A)
9. Round off applies to a document total, 50 paise upward, shown on its own line.
10. Tips are separate. They are never counted as sales or as money received for a bill. If a bill is cancelled, its tip is returned with the money unless the customer leaves it, and either way it is recorded.
11. Composition prints "Bill of Supply" with the required wording and no tax lines. Unregistered shows no tax. (A)
12. We never add a service charge automatically.
13. Each bill stores its own prices, rates and restaurant details, so later changes cannot alter it. Price is fixed when ordered; tax rate when the bill is made.
14. (1A extras) A business customer's name and GSTIN are captured before the bill gets its number. A large bill to an unregistered buyer may need name and address (the limit is to be confirmed). (A)

**Example (GST added):** 2 × ₹30 + 1 × ₹220 = ₹280. Discount 10% ₹28. Taxable ₹252. CGST ₹6.30, SGST ₹6.30. Total ₹264.60, round off +₹0.40, **pay ₹265**.

The [worked examples](#10-worked-examples) in section 10 are part of these rules. The accountant signs them.

## 2. Bill numbers and locking

1. A bill gets its number when it is printed, sent or paid, in the same save. From then on it is locked.
2. Food ordered after the bill is printed goes on a **second bill**. No cancellation is needed.
3. Numbers are consecutive per series, restart each financial year and are at most 16 characters. Credit notes have their own series.
4. At go-live our series uses a **new prefix**, so it cannot collide with numbers your old system issued this year. (A)
5. The financial year follows the actual date of issue. Reports also show the business day. (A)
6. If the PC clock is earlier than the last bill, or more than 24 hours after it, a manager must confirm the date shown before any bill is numbered. This is recorded.
7. After a restore, every bill, payment and credit note issued since the backup is recovered from the journal under its **original number**. If the journal is also lost, each is typed back from the printed or WhatsApp copy as a "recovered" document. Without a printer, many bills may have no outside copy, so the take-home backup matters more. A number with no copy anywhere is listed with the reason. Billing resumes only after the last bill and credit note numbers are confirmed. (A)

## 3. Corrections

| Situation | Action | Who |
|---|---|---|
| Change before the kitchen ticket | Edit freely | Cashier |
| Cancel food already sent | Reason; cancellation ticket prints, or shows on screen without a printer | Manager |
| Wrong bill, printed but unpaid | Cancel it (number kept) and issue a new one with the same food | Manager |
| Money to return | Numbered credit note linked to the bill | Manager |
| Wrong payment type recorded | Reversing and new entries; bill unchanged (see below) | Manager |
| Due that will not be paid (1A extras) | Write-off with reason | Owner |
| Complimentary | Zero bill with reason (A) | Manager |

**Wrong payment type.** If the day is still open, the drawer figure changes with the correction. If the day is already closed, only that day's totals by payment type are corrected, with a note against that day. No cash moves, so today's drawer is not touched.

**When a bill may be cancelled.** Only while its business day is open. After that day closes, the only correction is a credit note, so past sales and GST never change silently. Cancelling also clears any recorded due or delivery-person amount. (A)

**Cancelling a bill that has money on it.** The money must first be returned (recorded) or moved to the replacement bill. Moving it does not change the drawer. A cancelled bill ends with zero money against it.

**Credit note amounts** (A)

1. A credit note is for items, charges and quantities. A refund of a loose amount is not offered in release 1.
2. Start from each line's stored value **after** discounts. Never apply a discount again.
3. For part of a quantity, the value credited so far is line value × quantity credited so far ÷ line quantity, rounded half up.
4. Calculate tax per class and round off on everything credited so far, using section 1 rules 6, 7 and 9. Then subtract earlier notes, component by component.
5. When the whole bill is credited, the notes equal the original exactly. A single note's round off can be anywhere from −0.99 to +0.99.
6. A credit note first reduces any amount due, then any amount with a delivery person, then reverses any written-off amount. Only what is left is paid back. Money returned never exceeds money received on that bill. The cashier records whether it went back as cash or UPI.

Nothing is deleted. Every one of these is recorded with who, when and why.

## 4. Bill states, payments and dues

| State | Meaning |
|---|---|
| Open order | No number yet |
| Unpaid | Numbered, waiting for payment |
| With delivery person (1A extras) | Handed out for cash collection; cleared by a hand-over entry |
| Due | Recorded against a named customer |
| Paid | Fully received |
| Cancelled | Number kept, no money against it |

Delivery-app orders (1A extras) have their own states: accepted, handed over, cancelled.

- Split **payment** keeps one bill with several payments. Split **bill** (release 2) divides items before any number is given.
- Cash: the cashier enters the amount given and the screen shows the change. Only the bill amount (and any tip) enters the drawer.
- A payment type settled later by someone else, such as a food court card or coupon, is recorded under its own name, never as cash, and totalled separately at day close.
- Collections settle a customer's oldest due first.
- A due carried over from your old system is an opening balance (customer, amount, old bill number). Collecting it adds to the drawer, not to sales.
- UPI is confirmed by the cashier; a QR code on the bill does not prove payment.

## 5. Day closing

The day cannot close while any order is open, any bill is unpaid or any app order is only accepted: each must be paid, recorded as due, handed over or cancelled. Cash still with a delivery person may carry over only as a recorded amount, approved by a manager.

1. **For every bill that is not cancelled:** total − credit notes = money received − money returned + recorded due + recorded with delivery person + written off. Every cancelled bill must have money received − money returned = zero. Any bill that fails is named.
2. **Drawer:** opening + all cash received today (bills, tips, old dues, delivery hand-overs) + cash put in − all cash paid out (including tips paid out) − all cash returned = expected cash. Each movement is counted once.
3. **Difference:** counted − expected. Negative means short. Any difference needs a note.
4. UPI and card totals are shown for matching against the bank or app statement.

**If a day was not closed** (forgotten, or power off): billing is never blocked. A warning stays on screen and new bills belong to the new business day. A manager closes the old day, settling its open orders and unpaid bills as usual. If new sales have already started, it is marked "cash not counted" with a reason; the new day opens with the uncounted day's opening cash, which is not changed, and the next expected cash adds the movements of both days. Otherwise it is counted normally.

On a normal day, opening cash is suggested from the last count and can be changed before the day is closed.

## 6. Delivery-app orders (1A extras)

- Entered as their own order type: app name, app order number, items. A menu item may have a separate app price.
- A kitchen ticket prints, or shows on screen. **No bill from our series** is issued, and nothing enters the drawer.
- Their value is the app prices as entered. Their report shows that value and, using your price mode, the taxable value without GST. (A)
- They are not added to your payable GST because the app pays it. The app's payout and commission are matched outside this system in release 1. (A)

## 7. WhatsApp bill

- After a bill has its number, the cashier types the customer's mobile number and presses WhatsApp. The shop's WhatsApp opens with the bill written as text, and the cashier presses send.
- The system cannot know whether it was sent or received, so it records only that the WhatsApp button was pressed.
- A resend is marked DUPLICATE. Sending never changes the bill or the payment.
- The number is optional. It is used for the bill only, not offers, unless the customer agrees.
- It needs internet and WhatsApp Desktop logged in on the laptop. Without them billing carries on.
- A very long bill is sent as a short summary: shop, bill number, date, tax and total. (A)
- A customer who asks for paper gets it if a printer is set up.
- Whether a text message is enough as a GST bill must be confirmed. (A)

## 8. Reports for your accountant

Exportable to Excel for a chosen month:

- Sales by tax rate: taxable value, CGST, SGST, round off, total
- Bills to GST-registered customers, listed one by one with their GSTIN (1A extras)
- Credit notes
- Summary by service code (restaurant service is commonly 996331) (A)
- Bill series used: first number, last number, count and cancelled
- Delivery-app sales, grouped by app (1A extras)

This gives the accountant the figures for GST returns. It does not file anything. The table layout is checked against the current GST portal with the accountant before release. (A)

## 9. Questions for the accountant

1. Are the 5% and 18% rates right for each type of restaurant?
2. How should CGST and SGST be rounded?
3. When is a credit note needed, and when a cancel?
4. For bills after midnight, and on 31 March night, which date and year apply?
5. Are delivery and packing charges taxed, and at what rate?
6. How should complimentary bills and delivery-app sales be recorded?
7. Which item or service codes must the bill show?
8. After restoring a backup, is a "recovered" bill or a listed missing number acceptable?
9. Is a WhatsApp text message enough as a GST bill?
10. Above what amount must the buyer's name and address be shown?
11. How long must records be kept?
12. How should packaged drinks sold at MRP be taxed and shown?

The tax points here rest partly on secondary sources and on official texts dated 2020 and 2022. Later changes were not checked.

## 10. Worked examples

Regular 5%, GST added, round to rupee, unless stated. Amounts in ₹. The accountant signs this table.

| ID | Input | Expected |
|---|---|---|
| M1 | Section 1 example: 2 × 30 + 220, 10% off | Taxable 252.00; CGST 6.30; SGST 6.30; round +0.40; pay 265.00 |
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
| M12 | Pay 265.00 in three equal parts | 88.34 + 88.33 + 88.33; parts that do not add up to 265.00 are rejected |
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
| M31 | GST added shop: food 100.00 plus bottled water 20.00 marked price includes GST (test rate 5%) | Food 100.00 + 2.50 + 2.50. Water 19.04 + 0.48 + 0.48. Pay 125.00 |
| M32 | M1 bill: 100.00 paid, 165.00 written off; credit the whole bill | Write-off 165.00 reversed; 100.00 returned, not 265.00 |
| M33 | M1 bill: 100.00 paid, 165.00 with delivery person; credit the 220 dish (note 208.00) | Delivery amount 165.00 cleared; 43.00 returned; 57.00 stays paid |
| M34 | Day 1 opened with 1000.00, cash sales 500.00, not closed; day 2 has started with cash sales 300.00 | Day 1 closed as "cash not counted". Day 2 opens with 1000.00; next expected cash 1800.00 |

Boundary cases to add: bills at 23:59:59, 00:00 and the business-day cut-off; 31 March 23:59 and 1 April 00:00; 29 February 2028; bill number at the series maximum (16 characters pass, 17 refused at setup); clock set back one day and forward one year; rate changed while an order is open.

M32 and M33 belong to 1A extras and are tested when those are built.
