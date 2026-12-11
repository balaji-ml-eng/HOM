# HOM: restaurant billing software

**Final plan, 11 December 2026. No software has been built yet.**

Fast, offline billing for a small restaurant or food court shop in India: a counter laptop, bills by print or WhatsApp, then tablets and waiter phones.

## The plan in one page

```
 Waiter phones / tablets (1B)          Customer's WhatsApp
          |  shop Wi-Fi                        ^
          v                                    | internet
 +----------------- Counter laptop -----------------+
 |  Billing screen   Server   Database   Backup     |
 +--------------------------------------------------+
          |                          |
     Printers (optional)     Backup drive + pen drive
```

| | |
|---|---|
| **Built with** | TypeScript, React, Node.js, SQLite |
| **Speed** | Item added in 0.1 s; bill saved in 0.5 s (targets) |
| **Money** | Whole paise, locked bills, daily closing check, 34 worked examples |
| **First version** | Counter billing on a laptop, about 4 to 5 months including testing |
| **Next** | Tables and delivery (4 to 6 weeks), then phones and tablets (3 to 5 weeks) |

## Read in this order

| Document | Answers |
|---|---|
| [1. Product](docs/1-product.md) | What do we build, and what does it look like? |
| [2. Money rules](docs/2-money-rules.md) | How is money calculated and protected? (for the accountant) |
| [3. Technical](docs/3-technical.md) | Which technology, and how is it fast and safe? (for a developer) |
| [4. Build and launch](docs/4-build-and-launch.md) | In what order, how long, how tested, what do we need? |

## Your decisions

| Question | Suggested answer | Needed by |
|---|---|---|
| Does the food court let you use your own billing? | Ask the management | Before design |
| Tables or delivery needed on day one? | No | Before design |
| Waiters with phones, or counter service only? | Counter first, phones later | Before design |
| Printer or no printer? | Two 80 mm thermal printers | Before the printer trial |
| Who fixes faults, and which developer reviews the code? | A named person | Before money code |

## Words used

| Word | Meaning |
|---|---|
| KOT | Kitchen order ticket |
| MRP | The maximum price printed on a packaged item |
| 1A core, 1A extras | First version you switch to, and the additions right after |
| 1B | Tablets and waiter phones |
| Token | Number the customer waits with |
| Credit note | Official record of money given back |
| Day closing | Counting cash and checking totals at the end of the day |
| GSTIN | A business's GST number |
| Composition | A simpler GST scheme where no tax is charged to the customer |
| Journal | A running copy of every money change, for recovery |
| SQLite, WAL | The database, and its safe-writing mode |
| Server-Sent Events | How screens refresh by themselves |
| Mutation test | Changing a formula on purpose to see that tests notice |

## Before building starts

1. The accountant confirms the money rules
2. The cashier approves the screens
3. The printer and technology trial passes
4. A maintainer is named

## Rights

Copyright 2026. All rights reserved. No license is given to use or copy this work.
