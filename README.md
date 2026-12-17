# React Invoice App

POS frontend for invoicing, stock, clients, and retail ops. Talks to an Express + MongoDB API over REST with JWT auth and RTK Query caching.

> **Full stack (frontend + backend in one repo):** [Tufail-Ameen/multi-business](https://github.com/Tufail-Ameen/multi-business)  
> **Live demo:** [https://multi-business-ebon.vercel.app](https://multi-business-ebon.vercel.app)

---

## Problem

Shop owners need a fast UI to create invoices, keep stock accurate after every sale, and manage clients — without spreading work across spreadsheets. This app is that frontend: forms, lists, auth, and business-scoped screens on top of a real API.

---

## Architecture

```
Browser (CRA :3000)
  ├── React Router pages (invoices, stock, clients, auth, …)
  ├── Redux Toolkit + RTK Query  →  cache tags + mutations
  └── Axios client (JWT access + refresh)
           │
           ▼
     Express API (:5001)  — see multi-business / node-learning
```

`ecommerce/` is a separate Vite demo and is **not** part of the main invoice/POS path.

---

## Stack

| Area | Tech |
|------|------|
| UI | React 18, React Router, Bootstrap/custom CSS, Font Awesome |
| Forms | Formik + Yup |
| State / data | Redux Toolkit, RTK Query, Axios, Recoil (select UI state) |
| Tooling | Create React App, npm |

---

## Features

- Login / register with JWT + route guards
- Invoices: draft, pending, paid, cancel
- Clients CRUD
- Products & stock with movement history
- Works against mock API or live Express backend via env flags

---

## Run

```bash
git clone https://github.com/Tufail-Ameen/react-invoice-app.git
cd react-invoice-app
cp .env.example .env
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

### Env

```env
REACT_APP_API_BASE_URL=http://localhost:5001
REACT_APP_ENABLE_MOCK_API=false
```

Point `REACT_APP_API_BASE_URL` at a running backend (from [multi-business](https://github.com/Tufail-Ameen/multi-business) `node-learning/`).

### Demo login (when backend is seeded)

| Email | Password |
|-------|----------|
| `owner@invoice.test` | `Password123!` |

---

## Live demo

[https://multi-business-ebon.vercel.app](https://multi-business-ebon.vercel.app)

Screenshots and monorepo run instructions: [multi-business README](https://github.com/Tufail-Ameen/multi-business#screenshots).

---

## Folder map

```
src/
  services/     # RTK Query API
  api/          # endpoint checklist
  auth/         # login + guards
  lib/          # Axios + RTK baseQuery
  pages/        # Invoices, Clients, Stock, Login, …
docs/           # API contract, data model, roadmap
```

---

## Related

- Backend + monorepo: [multi-business](https://github.com/Tufail-Ameen/multi-business)
- Docs: [docs/API_CONTRACT.md](docs/API_CONTRACT.md)
