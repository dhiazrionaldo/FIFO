# FIFO — Lounge & Storage Inventory System

An inventory app for lounge and storage stock, issued first-in-first-out. It tracks opening and closing balances, orders and deliveries between storage and lounge, and storage cost, so the team knows what is in stock and what it costs.

**Live demo:** https://fifo-six.vercel.app

<!-- ![FIFO dashboard](docs/screenshot.png) -->

## Features

- **Dashboard**: stock summary and a storage expense overview chart (Recharts)
- **Storage and Lounge**: daily opening and closing balance
- **Orders**: lounge requests stock from storage; deliver and edit orders
- **Master data**: items and SKUs
- **History**: transaction log with date-range filter and drill-down detail
- **Auth** with Clerk

## Tech stack

Next.js 14 · React 18 · Tailwind CSS · shadcn/ui (Radix) · TanStack Table · Recharts · Microsoft SQL Server (`mssql`) · Clerk · Axios

## Getting started

```bash
git clone https://github.com/dhiazrionaldo/FIFO.git
cd FIFO
npm install
cp .env.example .env.local
npm run dev
```

| Variable | Purpose |
|---|---|
| `DB_SERVER`, `DB_DATABASE`, `DB_USER`, `DB_PASSWORD` | SQL Server connection |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | Auth |
| `NEXT_PUBLIC_API_BASE` | Base URL for the internal API |

## API overview

| Group | Routes |
|---|---|
| `/api/dashboard` | `getSummary`, `getStorageExpenseOverview` |
| `/api/storage` | `openingBalance`, `closingBalance` |
| `/api/lounge` | balances, `getAllLoungeData`, `getAllOrderList`, `deliverOrder`, `editLoungeOrder` |
| `/api/order` | create, list, deliver, edit |
| `/api/item_master`, `/api/sku` | CRUD |
| `/api/history` | list + `getDetail` |

## Author

Built by **Dhiaz Rionaldo**, [RTECH INDO](https://www.rtechindo.com).
