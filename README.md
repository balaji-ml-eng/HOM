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
| **Money** | Whole paise, locked bills, daily closing check, 30 worked examples |
| **First version** | Laptop billing, about 4 to 5 months including testing |
| **Next** | Phones and tablets, 3 to 5 weeks more |

## Read in this order

| Document | Answers |
|---|---|
| [1. Product](docs/1-product.md) | What do we build, and what does it look like? |
| [2. Money rules](docs/2-money-rules.md) | How is money calculated and protected? (for the accountant) |
| [3. Technical](docs/3-technical.md) | Which technology, and how is it fast and safe? (for a developer) |
| [4. Build and launch](docs/4-build-and-launch.md) | In what order, how long, how tested, what do we need? |

## Before building starts

1. The accountant confirms the money rules
2. The cashier approves the screens
3. The printer and technology trial passes
4. A maintainer is named

## Rights

Copyright 2026. All rights reserved. No license is given to use or copy this work.
