# 1. Product

[Home](../README.md) · **Product** · [Money](2-money-rules.md) · [Technical](3-technical.md) · [Build and launch](4-build-and-launch.md)

## Goal

Billing software for a small restaurant or food court shop that we own, can sell, and can trust with money. The first user is House of Madurai, Bangalore. The product name is not chosen yet.

| Promise | How we will know |
|---|---|
| Money is correct | Every rupee traces to a bill, payment, refund or cash entry, and the money tests pass |
| Billing never stops | Works without internet. A printer, backup, license, WhatsApp or AI fault cannot block a bill |
| Fast | The [speed targets](3-technical.md#4-speed) are met on the real laptop and phone |
| Simple and professional | The cashier approves the screens and learns billing in 15 minutes |
| Safe data | After a laptop failure, a spare computer is billing again within 30 minutes with the latest backup |

No software can be promised free of all mistakes. We reduce the risk with rules, tests and a trial, and we keep a fallback.

## Releases

Each release is finished and usable before the next starts. No button is shown that does not work.

| Release | In one line |
|---|---|
| **1A core** | Counter billing on a laptop. You go live with this |
| **1A extras** | Tables, own delivery, delivery apps and more, added after go-live |
| **1B** | Tablets and waiter phones |
| 2 | Kitchen screen, coupons, AI helper |
| 3 | Ready to sell to other shops |
| 4 | Staff tasks, stock, waste |
| 5 | Expenses, salary, profit |

### Release 1A core: what a food court counter needs

One laptop or PC. Printers are recommended but optional.

| Area | Included |
|---|---|
| Setup | Restaurant details, tax type, price mode, staff, payment types (including food court card or coupon) |
| Menu | Categories, items, simple add-ons, veg or non-veg, short codes, "price includes GST" mark for MRP items, sold-out switch, Excel import |
| Orders | Takeaway with token number |
| Billing | Discount, complimentary, hold, tips, packing charge, part payment (cash, UPI, card), cash given and change, due |
| Corrections | Cancel, refund, reprint marked DUPLICATE |
| Kitchen | Ticket with cooking notes, cancellation ticket, reprint |
| Bill to customer | Printed receipt, WhatsApp message, or both. UPI QR with the amount on the laptop screen |
| Cash | Opening cash, cash in and out, closing count, day summary. One drawer per day |
| Reports | Sales, items, payments, discounts and cancels, dues, GST report, Excel export |
| Safety | Staff PIN and roles, audit log, backup and restore, installer, safe update |
| Trial mode | Separate bill series, everything marked TRIAL, WhatsApp sending off |

### The counter flow

1. Tap or type the items.
2. Press Pay, choose cash or UPI. For cash, enter the amount given; the change is shown.
3. The bill gets its number. The **token number** is given at the first kitchen ticket or payment, whichever comes first, and starts again from 1 each business day.
4. The kitchen ticket prints for items not already sent. Without a printer, the screen shows the token and items large, and the cashier tells the kitchen.
5. Print, send by WhatsApp, or neither. The screen is ready for the next customer.

### Release 1A extras: after you have switched

Dine-in with table view, move table and move items; own delivery with delivery cash hand-over; Swiggy and Zomato orders typed in; business customer GSTIN; write-off of dues. Until then, delivery-app sales are recorded outside the system. A shop that needs one of these on the first day must say so before building starts.

### Release 1B: tablets and waiter phones

- Take and add to orders on a tablet or phone, and send them to the kitchen.
- The laptop stays the only place data is saved.
- Bills, payments, refunds and day closing stay on the laptop.
- Devices use the shop's own Wi-Fi router, not the food court or guest Wi-Fi.
- If Wi-Fi drops, the device keeps the unsent order and says clearly that it was not sent.
- A kitchen printer is needed for phone orders to reach the kitchen by themselves.

### Releases 2 to 5

| Release | Contents |
|---|---|
| 2 | Kitchen screen with wait-time colours, several kitchen printers, merge tables, split bill by items, combos, coupons, AI helper |
| 3 | License key, guided setup for a stranger, user guide, support terms, signed installer, automatic update with switch-back, tamper-evident audit chain, dark mode |
| 4 | Staff tasks (assign, repeat, checklist, instructions, photo proof, report), ingredients and recipes, automatic stock reduction, suppliers and purchase bills, waste with money lost |
| 5 | Expenses, shifts, attendance, advances and salary, profit and loss, delivery tracking |

### Later or not planned

| Item | Decision |
|---|---|
| Automatic UPI payment check (a payment company's QR for each bill) | Later release, after billing has proved correct. Needs a business account, internet and possibly fees. Not estimated |
| Automatic WhatsApp sending and reminders, SMS bills | Later, paid services |
| Swiggy and Zomato automatic connection | Orders are typed in from 1A extras. Their partner approval is unchecked |
| QR ordering, online ordering site, reservations, loyalty, multi-branch, card machine connection | Not planned. Each needs its own plan |
| Phone-only version without a laptop | Not planned |

## Settings each shop can change

| Setting | Choices | Starts as |
|---|---|---|
| Details | Name, logo, address, phone, GSTIN, FSSAI number, UPI ID, bill footer | Empty |
| Tax type | Regular 5%, composition, hotel 18%, not registered | Must be chosen |
| Menu prices | Include GST, or GST added (hidden for composition and unregistered) | Must be chosen |
| Round off | Nearest rupee, or none | Nearest rupee |
| Business day ends at | A time of day | 4:00 am |
| Order types | Takeaway; dine-in and delivery appear with 1A extras | Takeaway on |
| Printers | None, or 58 or 80 mm, USB or network | 80 mm |
| Bill series prefix | Short letters, checked to fit 16 characters | Chosen at setup |
| Charge tax class | Tax class for delivery and packing charges (A) | Same as food |
| Delivery and packing charge | Amount per order, editable on the order | Zero |
| Permissions | Who may discount, and the cashier's limit | Manager approves all discounts |
| Language | English. Kannada or others can be added later | English |

A change affects new bills only. Tax type can change only between business days and starts a new bill series.

## Who can do what

| Action | Cashier | Manager | Owner |
|---|---|---|---|
| Make bills, take payments, reprint | Yes | Yes | Yes |
| Open and close the day, cash in and out | Yes | Yes | Yes |
| Discount | Up to the set limit (starts at none) | Yes | Yes |
| Cancel, refund, complimentary, payment correction | No | Yes | Yes |
| Menu and reports | Sold-out switch only | Yes | Yes |
| Staff, settings, write-off, restore | No | No | Yes |

## Design

### Look

| We will | We will not |
|---|---|
| Use one brand colour plus neutrals | Use gradients, glow or large shadows |
| Use colour to mean something | Decorate with colour |
| Use one icon set | Use emoji as icons |
| Show many items in tight, aligned rows | Fill screens with large cards and space |
| Right-align amounts with equal-width digits | Let figures jump |
| Use short real words: KOT, Settle, Due | Add slogans or greetings |
| Show status with colour, word and shape | Rely on colour alone |

### Billing screen layout

```
+------------+------------------------------+---------------------+
| Categories | Search or short code         | Token 12   Takeaway |
|            |------------------------------|---------------------|
| Parotta    | [item] [item] [item] [item]  | 2  Bun Parotta   60 |
| Dosai      | [item] [item] [item] [item]  | 1  Kari Dosai   220 |
| Drinks     | [item] [item] [item] [item]  |---------------------|
|            |                              | Total           294 |
|            |                              | KOT   Hold   Pay    |
+------------+------------------------------+---------------------+
```

This is a starting sketch (5% GST added). The real design is approved on screen.

| Key | Does |
|---|---|
| Type name or code, Enter | Add item (`3*104` adds three) |
| `+` / `-` | Change quantity |
| F2 / F6 / F8 | New order / hold / kitchen ticket |
| F9 then Enter | Pay, cash already selected |
| F9, U, Enter | Pay by UPI |
| Esc | Close the top window |

Laptop F keys often need the Fn key and the browser uses some, so the keys are confirmed on the real laptop in step 1.

### How it behaves

- Billing works fully by keyboard, from item to payment. `3*104` means three of item 104.
- Buttons are large enough for a finger. Nothing depends on hover or dragging alone.
- Payment needs two deliberate presses, and a double press still makes one bill.
- Errors stay on screen until read, and say how to fix the problem.
- Every screen has designed empty, loading, error and not-connected states.
- Accessibility target: WCAG 2.2 AA.
- Main goal: a 3-item cash takeaway bill in under 10 seconds without a mouse.
- Font: IBM Plex Sans; Noto fonts are added when another language is.

### Screens

| Release | Screens |
|---|---|
| 1A core | Setup, login, billing, payment, WhatsApp send, manager approval, bill search, credit note, day open and close, reports, menu and settings, backup and restore |
| 1A extras | Table view, delivery hand-over, app order |
| 1B | Phone and tablet: tables, menu search, order, send |

### Approval

1. You give the menu, logo, table layout (if dine-in), screen size and a sample of current bills.
2. Claude makes clickable sample screens.
3. The cashier tries them on the real laptop (and later the phone): repeat order, add-on, split payment, wrong tap, keyboard only.
4. We change them until you and the cashier approve. Only then are they built.

Every screen also passes this check before you see it: no gradients, no cards inside cards, no pill buttons, no rows of "stat cards", no greetings or exclamation marks, no made-up data, and nothing copied from another product.
