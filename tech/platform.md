# Platform and release plan

> Early research notes, kept as background. [PLAN.md](../PLAN.md) and [TECH_PLAN.md](../TECH_PLAN.md) are the current plan and win where this differs.

11 December 2026. Planning only. Nothing here has been built, installed or tested on hardware.
**[U]** = unverified: from memory, a secondary source, or needs a test on real devices.

## 1. Decisions in short
| Topic | Decision |
|---|---|
| How it runs | Windows service with its own bundled Node; the screen is a browser |
| Installer | Inno Setup, signed |
| Printing | Draw each receipt and kitchen ticket as a picture, send as ESC/POS |
| LAN | Fixed IP address and a QR code to open it; `.local` name only as a bonus |
| HTTPS | Not needed for stage 1; optional local certificate later |
| Updates | Side-by-side versions, backup first, only when the cash day is closed |
| Backups | Encrypted, to a second drive after billing activity, plus off-site |
| License | Signed file checked offline; never stops billing |
| Code | One private repository, short branches, CI on Windows |

## 2. Thermal printing
**Tamil.** Most low-cost printers have no usable Tamil font. Epson lists a Tamil code page on some models only, and other brands differ. So we do not rely on printer fonts.

- Draw the whole receipt as a black and white image on the PC and send it with the ESC/POS raster command, in horizontal strips.
- One code path for English and Tamil, receipts and kitchen tickets, any brand.
- Width in dots is a printer setting: 384 for 58 mm, 576 for 80 mm. Some 80 mm models use 512 **[U]**.
- Font: Noto Sans and Noto Sans Tamil (OFL license), shipped with the app.
- Drawing library: `@napi-rs/canvas` (MIT). Correct Tamil letter joining is **[U]**. Fallback: render with the Edge browser already on Windows.

**Command library.**
| Library | License | Note |
|---|---|---|
| `@point-of-sale/receipt-printer-encoder` | MIT | **Choose.** Only builds bytes, so we control sending. Last activity may be 2024 **[U]** |
| `node-thermal-printer` | MIT | Popular fallback; mixes layout and sending |
| `receiptline` | Apache-2.0 | Good markup layout; Tamil not mentioned |
| `escpos` (node-escpos) | MIT **[U]** | Avoid: Windows USB needs a driver swap with Zadig |

We need few commands (start, image, cut, drawer pulse), so replacing the library later is cheap.

**Sending to the printer.**
- Network printer: plain TCP, usually port 9100. Reserve its IP address on the router.
- USB printer: send RAW bytes through the normal Windows print queue. No driver swapping. Call the Windows spooler through `koffi` (MIT) **[U]**. If a vendor driver rejects RAW data, use "Generic / Text Only" **[U]**.
- A service account may not see printers installed for one user only. Install printers for all users and test under the service account.

**UPI QR.** Build a `upi://pay` link (payee ID, name, amount, `INR`, bill number) and draw it into the receipt image.

- The QR does not confirm payment. The cashier checks and records it, as the plan says.
- Needs a UPI ID setting, which the plan's setup table does not have.
- Ask for a merchant UPI ID. Current NPCI rules for amount-filled QRs, especially with personal IDs, are **[U]**. Scan-test with several UPI apps.

**Cash drawer.** It plugs into the printer and opens with the `ESC p` pulse. Pulse on cash payment. A manual open needs a permission and is written to the audit record.

**Print safety.**
- Printing runs from a queue. A dead printer never blocks or undoes a bill.
- USB gives weak "did it print" feedback, so show a Reprint button. Reprints say DUPLICATE.
- A failed kitchen ticket raises a loud on-screen alert.

**Spike before stage 1:** one Tamil receipt with QR and drawer pulse on the real printer, USB and network, 58 and 80 mm. Waiting until stage 2 is too late for the biggest hardware risk.

## 3. Installer and running on Windows
| Option | For | Against |
|---|---|---|
| Electron | One window app, same browser engine everywhere | Large; server normally stops when the user closes or logs out; we still serve phones |
| Tauri | Small | Needs a Node side process plus a Rust toolchain; same logout problem |
| **Service + browser** | Starts at boot before login; same web app on every device; fewest parts | We must handle the service, shortcut and firewall ourselves |

**Choose service + browser.** The counter shortcut opens Edge in app or kiosk mode.

- Service wrapper: WinSW (MIT), pinned to a stable release **[U]**. Alternative: Servy (MIT). Not NSSM (unmaintained).
- Bundle a pinned `node.exe`. Customers will not have Node installed, and a system upgrade must not change ours.
- Node 24 is in maintenance support until 30 April 2028. Node 26 is the active long-term release. Decide before the first sale.
- Bundled SQLite must be 3.51.3 or later, because older versions have a rare WAL corruption bug. Recent Node 24 builds meet this. `node:sqlite` is still "release candidate" in Node 24.
- Program in `Program Files`. Data, logs and backups in `ProgramData`, readable only by the service and administrators.
- Run as a limited service account, not LocalSystem.
- Installer also: turns off PC sleep, sets Windows Update active hours, checks the clock and time zone, offers restore from backup. Uninstall keeps data.
- Require 64-bit Windows 11. Windows 10 is out of normal support; decide whether to accept it.
- Installer tool: Inno Setup (asks commercial users to buy a license). NSIS is the free fallback. WiX charges a fee above a revenue threshold.
- Sign the installer and program files. Microsoft's low-cost Artifact Signing does not currently cover India, so a seller based there needs an OV certificate on a hardware token or cloud signing. SmartScreen may still warn at first **[U]**.

## 4. Local network, firewall, HTTPS
**Finding the counter PC.**
- Reserve its IP address on the router. This is a written setup step.
- Counter screen shows the address and a QR code. Kitchen screens and phones scan once and bookmark.
- `name.local` works on some devices only; Android support varies. Do not depend on it.
- If the IP changes, the counter shows a warning and a new QR.
- New devices need a one-time pairing code approved on the counter, then a staff PIN.

**Firewall.** The installer opens one TCP port, for our program only, on Private networks only. Windows often marks Wi-Fi as Public; setup detects this and asks the owner to change it. Never open the port on the router to the internet.

**Wi-Fi.** Staff devices go on a password-protected network separate from guest Wi-Fi.

**HTTPS and the camera.**
- Taking a photo with a normal file field (`capture` attribute) opens the phone camera without HTTPS **[U, test on Android and iPhone]**. This covers task proof and expense bills.
- HTTPS is required for live camera preview or code scanning inside the page, keeping the screen awake from the page, offline app install, and some browser functions such as `crypto.randomUUID`. Developers must not use these over plain HTTP.
- Without HTTPS, set kitchen tablets to never sleep in device settings. PINs cross the Wi-Fi unencrypted, hence the separate network.

| If HTTPS becomes necessary | Trade-off |
|---|---|
| **Local certificate authority per restaurant (preferred)** | Works offline; each phone must install and trust it once |
| Public certificate on our own domain | No phone setup; needs internet renewal (lifetimes falling to 45 days), a DNS service, and some routers block it **[U]** |
| Self-signed, click through warning | Rejected: trains staff to ignore warnings |

Serve the web app only from the counter PC. Browsers restrict public websites that call local devices.

## 5. Updates and rollback
1. Check for an update when online. Never required to keep working. Pen-drive install also supported.
2. Verify the package signature.
3. Install only after day close, with the owner's click. Never automatic in service hours.
4. Take and verify a backup. Unpack the new version beside the old one.
5. Stop, switch, run database changes in one transaction, start, run a health check (database opens, money totals match).
6. If the check fails, switch back and restore the pre-update copy automatically.

- **Once new bills exist, never restore the old database.** Fix forward, or switch program version only.
- So database changes only add things for at least one release, and the previous version must run on the new database. CI tests this.
- Release to the trial restaurant first, then a few, then all.
- Files hosted on a cheap static or object store, not the private code repository **[U on price]**.

## 6. Backups
- Use SQLite's online backup (`node:sqlite` has `backup()`) or `VACUUM INTO`. Never copy the live file, and never keep it in a synced folder.
- **When:** within about a minute of a settled bill to a second drive; at day close; before every update. A daily copy alone loses a day of bills.
- **Where:** a second drive or pen drive, and an off-site copy. A service cannot see a user's cloud drive reliably, so write to a local folder that the owner's sync app uploads **[U]**.
- Encrypt (they hold customer phones and salaries). Print a recovery key at setup. Without it, a backup cannot be opened.
- Keep about 48 recent, 30 daily, 12 monthly, plus year-end. Tax record retention (about 6 years) to be confirmed by the accountant **[U]**.
- Check each copy opens and passes SQLite's integrity check. Test a full restore automatically each week.
- Show a clear warning if there has been no good off-PC copy for 24 hours.
- **Restore rule:** a restore may be missing bills already printed. Before billing resumes, staff enter the last printed bill number; the system continues after it and records the missing numbers with a reason. The accountant must approve this.

## 7. License key
- A small file signed with Ed25519 (built into Node): restaurant ID, business name, GSTIN, modules, update-until date. The app holds only the public key.
- No online check needed. The private key stays offline with the seller, with a safe second copy.
- Checked at start-up and day open, never during billing. A missing or bad license never stops an open day.
- Recommended model: use forever, pay yearly for updates and support. Expiry only stops new updates.
- If subscription is wanted instead: warnings, then 30 days grace, then limits applied only at a new day. Old bills, reports, export and backup always stay open.
- Do not lock to hardware. Record a PC fingerprint and note changes, so a dead PC is not a lockout.
- A wrong clock only raises a warning.
- It can be bypassed by a determined person. Accept that; support and updates are what is paid for.

## 8. Logs and remote support
- `pino` (MIT) logs, rotated, kept about 14 days.
- Log only listed safe fields: IDs, event names, error codes, versions. Never names, phones, addresses, PINs, UPI IDs, salaries, request bodies or license contents.
- The money audit record lives in the database and is separate from logs.
- "Create support file" button: logs, versions, printer and network checks, settings without secrets. No database. The owner sees it and sends it.
- No automatic usage reporting or crash upload by default.
- Screen sharing only when the owner starts it, with no always-on access. Start with Windows Quick Assist (terms for paid vendor support **[U]**). Paid option: AnyDesk. Do not bundle RustDesk (AGPL).
- If we ever receive a database copy, we need written consent and a delete date. India's data protection duties apply mainly from May 2027; ask a lawyer.

## 9. Repository, branches and CI
- Own private repository for `restaurant-app`. npm workspaces: `server`, `web`, `money` (pure calculations), `printing`, `installer`.
- Trunk-based: protected `main`, short branches, pull requests. Releases are tags `vX.Y.Z`. Urgent fixes branch from the tag and merge back.
- Branch protection on a private GitHub repository needs a paid plan **[U]**.
- Every pull request: type check, lint, money unit and random tests, then Windows integration tests (database, upgrade from the previous release, backup and restore, receipt images compared to approved samples).
- Release tag: build installer on Windows, sign, publish checksums, parts list (`npm sbom`) and notices. Then a manual checklist on a clean PC with a real printer.
- A hardware signing token cannot be used by hosted CI; sign on a release PC or use cloud signing.
- No signing or license keys in the repository. Commit the lock file and install with `npm ci`.

## 10. Third-party license check
- Allow: MIT, Apache-2.0, BSD, ISC, 0BSD, zlib, OFL (fonts).
- Review by hand: MPL, LGPL, custom terms.
- Block: GPL, AGPL, SSPL, non-commercial, no license.
- CI runs `license-checker-rseidelsohn` and fails on anything not allowed **[U]**.
- Check separately what npm tools miss: Node, SQLite, WinSW, fonts, icons, installer, any bundled program.
- Ship a third-party notices file. Do not copy code from other POS products.

## 11. Costs
Prices change; confirm before buying. All amounts **[U]**.

| Item | Needed? | Rough cost |
|---|---|---|
| Code signing certificate | Before selling | About US$220 a year from resellers, plus token or cloud signing fee |
| Inno Setup commercial license | Requested, before selling | One-time; third-party range US$140 and up |
| GitHub paid plan | Recommended | About US$4 per user a month; CI minutes may add cost |
| Update file hosting and a domain | Before selling | About US$1 to 5 a month |
| Remote support tool | Optional | Quick Assist free; AnyDesk from about US$29 a month |
| Per restaurant: UPS, pen drive, router | Yes | Buyer's hardware; price locally |
| Libraries and fonts | Yes | Free |

## 12. Risks
| Risk | Response |
|---|---|
| Tamil shaping or a printer fails with image printing | Spike before stage 1; keep a short list of tested printers |
| Image printing is slow on a cheap printer | Measure; use printer text for English kitchen tickets if needed |
| Antivirus or SmartScreen blocks install | Sign everything; submit false positives |
| Windows update or reboot during dinner | Active hours; service starts by itself |
| Counter IP changes, phones lose connection | Router reservation; warning and new QR |
| Update breaks a restaurant | Day-closed rule, backup, auto switch back, staged release |
| Disk dies | Second-drive and off-site copies; written restore steps |
| Staff disable backup by removing the pen drive | On-screen warning |

## 13. Open conflicts for the team
1. The plan says Node is already on the computer; a sold product must bundle it. Node 24 or 26?
2. The trial comes before the "Selling" stage, but needs a basic installer, backup and safe updates.
3. Printing is stage 2; the printer spike should happen before stage 1. Printer model is not yet known.
4. "Daily backup" in the plan is too weak for gapless bill numbers (section 6).
5. License model, perpetual or subscription, is a business decision.
6. Add to setup settings: UPI ID, printer connection type, dots width, backup location.
7. Is HTTPS wanted from the start for PIN safety, despite the phone setup work?

## Main sources
[Node SQLite](https://nodejs.org/download/release/latest-v24.x/docs/api/sqlite.html), [Node release dates](https://github.com/nodejs/release), [SQLite WAL bug](https://sqlite.org/wal.html), [Certificate lifetimes](https://letsencrypt.org/2025/12/02/from-90-to-45), [Local network access](https://developer.chrome.com/blog/local-network-access), [Signing options](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options), [receiptline](https://github.com/receiptline/receiptline), [Encoder](https://npmjs.com/package/@point-of-sale/receipt-printer-encoder), [Inno Setup purchase](https://jrsoftware.org/isorder.php), [WiX fee](https://docs.firegiant.com/wix/osmf/)
