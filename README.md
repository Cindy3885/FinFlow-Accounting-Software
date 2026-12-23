# FinFlow

**Understand your books. Take control of your business.**

FinFlow is a free bookkeeping and accounting web app for small businesses in South Africa. It is built so that **anyone can use it, even if they know nothing about accounting.**

**Live app:** [https://finflow.cindy-swig26.workers.dev/]

---

## Why FinFlow exists

Most accounting software assumes you already speak "accountant". Debits, credits, ledgers and reconciliations put many first-time business owners off, and they end up with a shoebox of slips and a stressful tax season.

FinFlow starts from the opposite idea:

- **You should not need to know accounting to keep proper books.** FinFlow does the accounting behind the scenes and speaks plain language.
- **You should always know what to do next.** The dashboard's "What's Next?" shows one clear task at a time, based on your real records.
- **It should be free.** No subscription, no credit card, no hidden paid services.
- **It should work on a phone.** Big buttons, simple lists and no sideways scrolling.
- **It should teach as you go.** Short lessons and a plain-language glossary are built in.

It is made for sole proprietors, freelancers, tradespeople, shops, startups and anyone running a small business who wants their money in order.

---

## What you can do with FinFlow

| Area | What it does |
|---|---|
| **Guided start** | Answer a few simple questions and your books are set up for you. A brand-new business can start with nothing to enter. |
| **What's Next?** | One focused task at a time, such as an overdue invoice or a missing VAT number. It disappears when your records show it is done. |
| **Money In** | Customers, invoices (with VAT), income received and payments. |
| **Money Out** | Suppliers, supplier bills, expenses and receipt photos. |
| **Banking** | Import a bank statement (CSV), match each line to your records, record what you forgot, and reconcile with your bank. |
| **Reports** | Profit & Loss, Balance Sheet, Trial Balance, "who owes you" and "who you owe", and an audit trail. |
| **Switch to FinFlow** | Move over from Sage, Xero, QuickBooks, Zoho, Excel or Google Sheets using CSV files. |
| **Tax & SARS guidance** | Shows which returns may apply to you (VAT201, ITR12, ITR14, IRP6, EMP201, EMP501), keeps a deadline calendar, reminds you inside the app, and walks you through each return step by step. |
| **Help & Training** | 12 short lessons and a glossary written for beginners. |
| **Connected apps** | A secure connection for TradeFlow, StudioFlow and other apps, with duplicate protection. |
| **Download my data** | A full backup (JSON) and a journal export (CSV) whenever you want one. |

### A note on tax

FinFlow **helps you prepare**. It does **not** submit anything to SARS, does not act for you as a tax practitioner, and never asks for your SARS eFiling password, login details, one-time PINs or authentication codes. You submit and pay yourself on the official SARS website. Deadlines that FinFlow only estimates are clearly labelled as estimates, and only dates that SARS published or that you confirmed trigger countdown reminders. Please read the tax notice inside the app. This notice should be reviewed by a South African legal professional before FinFlow is offered commercially.

---

## How it is built

FinFlow is deliberately simple, so it can run for free and be easy to maintain.

### Technology

| Layer | What is used |
|---|---|
| **Language** | **JavaScript** (not Python), using modern ES modules. Plain HTML and CSS. |
| **Front end** | No framework and no build step. The pages are built with small JavaScript modules in `public/`. |
| **Back end** | One **Cloudflare Worker** (`src/worker.js`) serving a JSON API from `src/api/router.js`. |
| **Database** | **Cloudflare D1** (SQLite). Local development and tests use Node's built-in SQLite, and the same code runs in both. |
| **Hosting** | **Cloudflare Workers** (free plan), with the website files served as static assets. |
| **Code and deployment** | **GitHub**, connected to Cloudflare so that changes can be deployed from this repository. |
| **Tests** | Node's built-in test runner (`node --test`), 70 automated tests, plus browser checks at phone size. |

There are no paid services, no external AI services at run time and nothing that needs a credit card.

### Accounting design

- **Real double-entry bookkeeping.** Every entry must balance (debits equal credits), and this is enforced by the database itself, not only by the app.
- **Money is stored in whole cents**, never in decimals, so there are no rounding surprises. VAT calculations use exact integer arithmetic.
- **History is never silently changed.** Posted entries cannot be edited or deleted. Mistakes are fixed with a reversal or a correction, and both stay visible. Every change is written to an audit trail.
- **Locked periods.** Once a bank reconciliation is completed, that period cannot be changed by accident.
- **Duplicate protection.** Imports and connected apps use unique IDs and idempotency keys, so the same record is never booked twice.
- **VAT rates are data, not code.** The 15% standard rate is stored as an editable setting.
- **Free-tier friendly.** Imports are done in small chunks so they stay within Cloudflare's free limits.

### How it was developed

FinFlow was designed and built step by step in milestones, with testing at each stage:

| Milestone | Content |
|---|---|
| 0 | Architecture and free-tier planning |
| 1 | Foundation: sign-up, sign-in, onboarding, chart of accounts |
| 2 | Accounting engine: balanced journals, reversals, audit trail |
| 3 | Everyday bookkeeping: customers, suppliers, invoices, bills, expenses, payments, receipts |
| 4 | "Switch to FinFlow" migration wizard |
| 5 | Integration API for TradeFlow and StudioFlow, and a start-from-scratch path for first-time users |
| 6 | Banking, reconciliation, Profit & Loss, Balance Sheet, ageing |
| 7 | Tax & SARS guidance, Help & Training, data download, polish |

The product idea, requirements and direction come from Cindy Swigelaar. The code was written with the help of an AI assistant (Claude, by Anthropic), working from her detailed brief and checking each milestone with automated tests and real browser tests.

---

## Security and connection

- **Encrypted connection.** The app is served by Cloudflare over **HTTPS**, so everything between your browser and FinFlow is encrypted in transit. The site also tells browsers to always use HTTPS (HSTS).
- **Passwords are never stored.** Only a salted, slow hash (PBKDF2-SHA-256) is kept. Sign-in attempts are throttled.
- **Safe sessions.** Sessions use secure, HttpOnly cookies. Only a hash of the session token is stored on the server.
- **Browser protections.** A strict Content Security Policy blocks injected scripts, and the app never inserts your data as raw HTML. The site cannot be shown inside another website's frame. Write requests from other websites are rejected.
- **Your data stays separate.** Every business's records are kept apart, and the database refuses entries that cross between businesses.
- **No secrets in the front end.** There are no API keys or passwords in the code that runs in your browser. Keys for connected apps are shown once, stored only as hashes, limited to chosen actions and can be revoked.
- **Receipts are handled carefully.** File types are checked, and receipts are served in a locked-down way so they cannot run code.
- **Tax privacy.** FinFlow never asks for or stores SARS logins or authentication codes.

No online service can promise perfect security. Choose a long, unique password, keep your own backups using **Settings > Download my data**, and report anything suspicious.

---

## Run it on your own computer

You need [Node.js](https://nodejs.org) 22.13 or newer.

```bash
npm run dev     # runs the app locally with a local SQLite file
npm test        # runs the 70 automated tests
```

The local copy is for trying FinFlow out. Keep real business records on your hosted copy.

## Put your own copy online (free)

1. Create a free Cloudflare account (no credit card needed) and a free GitHub account.
2. In Cloudflare, create a D1 database called `finflow` and put its ID in `wrangler.toml`.
3. Apply the SQL files in the `migrations/` folder in order (`0001` to `0005`).
4. Deploy with `npx wrangler deploy`, or connect this repository in Cloudflare so it deploys from GitHub.

A step-by-step guide for beginners is in [`docs/DEPLOY.md`](docs/DEPLOY.md). Windows users can also double-click `Deploy FinFlow.bat` after installing Node.js.

### Free plan limits

The free Cloudflare plan allows 100,000 requests a day, and for the database 5 million rows read and 100,000 rows written a day. This is plenty for a small business. If a limit is ever reached, the app pauses until the next day. It never charges you. Check Cloudflare's current limits before relying on these figures.

---

## Project layout

```
public/        the website: pages, styles and shared helpers
src/api/       the API routes
src/core/      accounting, bookkeeping, banking, tax and guidance logic
src/db/        database adapters (Cloudflare D1, local SQLite)
migrations/    database structure, applied in order
docs/          architecture, integration standard, tax guide, deployment guide
test/          automated tests
```

More detail: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), [`docs/INTEGRATION-STANDARD.md`](docs/INTEGRATION-STANDARD.md), [`docs/TAX-AND-SARS.md`](docs/TAX-AND-SARS.md).

---

## Current limits

- The first release leaves out payroll, full inventory, depreciation, loans, multi-currency, budgeting, forecasting and customer portals.
- Tax features are guidance only, not tax advice.
- Credit left over when a customer overpays is kept "on account" but is not applied automatically to their next invoice yet.
- Only CSV files are imported, not XLSX.

## Contact

© Cindy Swigelaar — [+27 66 230 9214](https://wa.me/27662309214) (WhatsApp)
