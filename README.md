# Pulse Manager

A frontend inventory management application for restaurant and F&B operations — track stock, suppliers, usage, and waste in one lightweight, self-contained tool.

## Overview

Pulse Manager helps a restaurant or kitchen manager monitor ingredient stock levels, coordinate with suppliers, and log day-to-day stock movements (incoming stock, usage, and waste) without needing a backend server. All data lives in the browser via `localStorage`, making it ideal for demos, prototyping, or offline-first internal tools.

## Features

- **Authentication (demo)** — Login/logout flow gating access to the app, backed by `sessionStorage`.
- **Dashboard** — Inventory health score, weekly cost-of-goods (HPP) trend, quick actions, and priority alerts.
- **Inventory (Gudang)** — Searchable, filterable, sortable stock table (by name, quantity, or status) with edit and delete actions.
- **Supplier management (Pemasok)** — Supplier directory with category filters, performance stats, add/delete suppliers, CSV export, and a detail view with contact info and transaction history.
- **Stock input** — Add new stock with supplier, quantity, price, and expiry date; merges into existing inventory automatically.
- **Usage recording (Catat Penggunaan)** — Deducts ingredient stock and reflects the change across inventory in real time.
- **Waste recording (Catat Waste)** — Logs wasted quantity and reason, deducting from both ingredient and inventory stock.
- **Stock movement history** — Every stock addition, usage, and waste event is timestamped and listed on the Inventory page.
- **Notifications** — Unread badge, mark-as-read (single/all), and generated automatically from stock and supplier events.
- **Confirmation dialogs** — Destructive actions (deleting inventory items or suppliers, resetting demo data) require explicit confirmation via an in-app modal.
- **Form validation** — Inline validation for required fields, numeric/positive quantities, valid email format, and duplicate supplier names.
- **Empty states** — Clear messaging when inventory, suppliers, notifications, or history have no results.
- **Reset demo data** — One-click restore of all data to its original demo state (Menu → Account).
- **localStorage persistence** — Inventory, suppliers, notifications, and stock history all survive page refresh.
- **Responsive layout** — Works across desktop, tablet, and mobile with a bottom navigation bar on smaller screens.

## Technology Stack

- HTML5
- Tailwind CSS (via CDN, custom theme configuration)
- Vanilla JavaScript (no frameworks, no build step)
- localStorage / sessionStorage
- Material Symbols (icon font)

## Project Structure

```
pulse-manager/
├── index.html     # All pages/views (login, dashboard, inventory, suppliers, forms, modals)
├── app.js         # State, rendering, persistence, and all interaction logic
├── styles.css      # Small set of custom styles not covered by Tailwind utilities
└── assets/         # Local product images
```

## Authentication

Pulse Manager uses a **frontend-only demo authentication** flow. Any non-empty email/username and password will log you in — there is no server-side verification. The session is stored in `sessionStorage` and persists across page refreshes, but clears when the browser tab/session ends.

This is intended for demonstration and prototyping only and is **not** a substitute for real, server-side authentication.

## Data Persistence

All inventory items, suppliers, notifications, recent stock inputs, and stock movement history are stored under a single `localStorage` key (`pulse-manager:v1`) and reloaded automatically on startup. Data updates (adding stock, recording usage/waste, editing or deleting items) are saved automatically. Use **Menu → Reset Data Demo** to clear stored data and restore the original demo dataset.

## Getting Started

1. Download or clone this repository.
2. Open the `pulse-manager` folder.
3. Serve it with any local static server (recommended, so relative asset paths resolve correctly), for example:
   ```
   npx serve pulse-manager
   ```
   or simply open `pulse-manager/index.html` directly in a modern browser.
4. Open the local URL shown in your terminal (or the opened file) in your browser.

## Demo Account

There are no fixed credentials. Enter **any email/username and any password** (both fields just need to be non-empty) to sign in.

## Browser Support

Latest versions of Chrome, Firefox, Safari, and Edge. Requires JavaScript and `localStorage`/`sessionStorage` support.

## Project Notes

This is a frontend-only inventory management application built for demonstration purposes. Authentication and data persistence are implemented client-side and are not intended for production use with real, sensitive, or multi-user data.
