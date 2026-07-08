# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

하모닐란 재고 관리 시스템 (Harmonilan Inventory Management System) — a small internal web app for a hospital/clinic to track prescriptions (처방), receipts/incoming stock (입고), and per-floor usage (사용) of "Harmonilan" pouches (200ml and 500ml sizes), across floors 2–7.

The entire app is three files:
- `server.js` — Express + better-sqlite3 backend, serves the API and static frontend.
- `public/index.html` — the entire frontend: HTML, CSS, and JS all in one file (no build step, no framework, no bundler).
- `시작.bat` — a Windows batch script for non-technical staff to double-click and start the server (checks for Node.js, runs `npm install` on first run, prints the LAN IP for mobile access, then runs `node server.js`).

There is no test suite, linter, or build tooling configured in this repo.

## Development commands

```bash
npm install          # install dependencies (express, better-sqlite3, cors, xlsx)
npm start            # node server.js — runs the server on PORT (default 3000)
```

The server binds to `0.0.0.0` so it's reachable from other devices on the LAN (mobile phones), which is the intended usage pattern (see the console output in `server.js` and `시작.bat`).

- `DB_PATH` env var overrides the SQLite file location (defaults to `harmonilan.db` in the repo root). The DB file and `*.db-journal` are gitignored.
- There is no separate dev/prod mode, no env file convention beyond `PORT`/`DB_PATH`, and no process manager config — just run `node server.js`.

To manually verify a change: start the server, open `http://localhost:3000`, and click through the relevant tab (there's no automated test to run instead).

## Architecture

**Backend (`server.js`)** is a single file with no route modules/controllers — everything (schema setup, migrations, and all routes) lives inline in one place, grouped by feature with Korean box-drawing comment headers (처방 API / 입고 API / 사용 API / 월간 요약 API / 엑셀 다운로드 API). When adding a new endpoint, follow this same flat, single-file style rather than splitting into separate route files.

- **Schema migration on boot**: on every startup, `server.js` checks each of `prescriptions`, `receipts`, `usages` for an `entered_by` column via `PRAGMA table_info` and `ALTER TABLE ... ADD COLUMN` if missing, before `CREATE TABLE IF NOT EXISTS` runs. This is the pattern to follow for any future schema change on an existing deployed DB — additive, idempotent, defensive column checks rather than a migration framework.
- **Three core tables**, all with the same shape (`date`, `entered_by`, `note`, `created_at`), plus table-specific fields:
  - `prescriptions`: `size` (200|500, CHECK constrained), `pouches`
  - `receipts`: `size`, `boxes`, `pouches` (derived server-side: 200ml = 22 pouches/box, 500ml = 15 pouches/box — see `pouchesPerBox` in the `POST /api/receipts` handler)
  - `usages`: `floor` (2–7, CHECK constrained), `size`, `pouches`
- **Stock math** (used in both `/api/summary` and `/api/export`): current stock = all-time `SUM(receipts.pouches) - SUM(usages.pouches)` for that size; "undelivered this month" = `SUM(prescriptions.pouches) - SUM(receipts.pouches)` for that month/size. There's no `stock` column — it's always computed on read.
- **Query pattern**: list endpoints (`GET /api/{prescriptions,receipts,usages}`) filter by optional `year`+`month` (combined into a `YYYY-MM` prefix `LIKE` match against `date`) and optional `size`. Follow this same query-param convention for any new list endpoint.
- **Excel export** (`GET /api/export`): builds a multi-sheet `xlsx` workbook in-memory with the `xlsx` package (요약/층별사용량/처방기록/입고기록/사용기록 sheets) and streams it back with a UTF-8-encoded Korean filename via `Content-Disposition`.
- No auth/session system: `entered_by` is a free-text name field the user picks/enters via the frontend (see `getUser()`/`registerName()` in `index.html`, backed by `localStorage`), not an authenticated identity.

**Frontend (`public/index.html`)** is a single static page with no client-side router or framework:
- One `<style>` block, one body with a tab bar, and one `<script>` block at the bottom.
- Five tabs, each a `<div id="tab-{name}" class="content">`, toggled via `switchTab(name)`: `dashboard` (현황), `prescription` (처방), `receipt` (입고), `usage` (사용), `report` (월간 — the Excel export view).
- Each tab has its own `load*()` function (`loadDashboard`, `loadPrescriptions`, `loadReceipts`, `loadUsages`, `loadReport`) that calls the small `api(path, method, body)` fetch wrapper and re-renders that tab's DOM directly (no virtual DOM/templating library — plain `innerHTML`/template literals).
- Per-tab month navigation is handled generically through `shiftMonth(key, delta)` plus a `change*Month(d)` wrapper per tab, all reading/writing a shared month-state object.
- `entered_by` for new records comes from `getUser()`, which reads a name previously saved to `localStorage` under `harmonilan_user` via `registerName()` — this is the closest thing to a user identity in the app.

When making changes, keep this single-file, no-build-step style: don't introduce a bundler, framework, or route-splitting unless explicitly asked, since the whole point of this app's structure is that it can run with just `node server.js` and no build pipeline.
