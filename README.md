# FLOW Logistics — container shipping operations platform

FLOW Logistics is an Egyptian container-shipping line. This is the operations platform I built for it: one system for the line's masters, routes, voyages, bookings, expenses, invoices, reports and container tracking, replacing a booking desk run on spreadsheets and email.

- Source code: https://github.com/flowmarineeg/Flow-Marine (public, in the client's GitHub organization)

## Who it is for

A container line sells space on vessels, not products. The people using this system are the booking desk that enters and confirms cargo, the agents abroad who book against a voyage, finance, and management that needs to know what a voyage actually earned. Their work is container-level and repetitive: the same vessel and route sailed a hundred times, a hundred bookings per voyage, one invoice per booking, one expense per port call. So the system had to hold the masters once, generate the operational records from them, and keep every number traceable back to a booking.

## What it does

- **Masters** — vessels, agents, ports and locations, container types, expense types, services and routes, each with its own CRUD screen and validation.
- **Rounds and voyages** — a round defines the rotation; voyages are generated from it with port calls, and the voyage is the unit everything else hangs from.
- **Bookings in two layers** — a manual booking captures the commercial deal as cargo rows (container type, quantity, rate) and computes total freight, total TEU and total units; an operational booking then tracks each container through its lifecycle: container number, VGM, DG/IMDG flags, and status from pending through final loading.
- **TEU capacity engine** — capacity per voyage is computed from the container mix, so a voyage cannot be overbooked silently.
- **Bulk booking import** — an Excel-style import path for bookings and discharge updates, so a desk with hundreds of bookings does not type them one by one.
- **Expenses** — voyage- and port-level costing, with expense types as masters and a per-voyage profitability view.
- **Invoices and payments** — invoices against bookings with explicit payment allocation, so a payment is applied to a named invoice rather than guessed.
- **Reports** — a reporting module covering the operational and financial views the line asks for, including voyage profitability.
- **Export** — a bulk export module that produces Excel and ZIP archives across the main modules.
- **Tracking and audit log** — container tracking plus an audit trail of who changed what.
- **Dashboard** — a widget-based dashboard of the numbers the desk watches daily.
- **Access control** — roles and per-permission checks enforced on the API, not just hidden in the UI.

## How it is built

| Layer | What it is |
| --- | --- |
| Front end | Next.js 16 (App Router), React 19, Tailwind CSS 4, TanStack Query, React Hook Form, Chart.js |
| API | Node.js with Express 4, one module per domain |
| Database | MongoDB through Mongoose 8 |
| Auth | JWT in an httpOnly cookie, bcrypt password hashing, per-route permission checks |
| PDFs | pdfkit, generated server-side |
| Spreadsheets and archives | ExcelJS for Excel, archiver for ZIP |
| Uploads | multer with sharp for image handling |
| Hardening | helmet, rate limiting, compression, request logging |
| Deployment | Docker Compose — the front end and the API as two containers |

## Architecture

The backend is a modular monolith. Every domain is a folder under `backend/src/modules/` holding its controller, model, routes, service and validation, with shared middleware, config and utilities alongside. The modules that exist in the code today:

```
agents        auditLogs     auth          bookings      capacity
containerTypes counters     dashboard     expenseTypes  expenses
export        invoices      locations     permissions   reports
roles         rounds        routes        services      tracking
users         vessels       voyages
```

Twenty-three modules. Bookings is the heaviest: it carries both the operational booking and the manual booking, their services and validation, and the import path.

The front end is a Next.js App Router application with two route groups, `(auth)` for the login screen and `(dashboard)` for the application, with a page per module: bookings, voyages, rounds, routes, services, vessels, agents, locations, container types, expense types, expenses, invoices, reports, export, tracking, audit logs, users, roles. The API is served under `/api/v1` and the browser sends the auth cookie automatically.

Both halves ship as containers from one compose file, so a new environment is a clone and a compose up.

## The parts I would point at

**Two booking layers on one voyage.** The commercial deal and the container's operational life are different records with different owners and different edit rhythms. Splitting them means the desk can record a booking before a container number exists, and the operations team can move containers through loading without touching the freight figures.

**Capacity computed, not trusted.** The capacity module derives a voyage's load from its bookings, so an overbooked voyage is a number the system knows rather than a discovery at the port.

**Payments allocated to invoices.** A payment record names the invoice it settles. It is the difference between an accounts view that reconciles and one that merely looks plausible.

**Port-level costing into voyage profitability.** Expenses carry the voyage and the port, so the profitability report can answer which leg of a rotation loses money, not only whether the voyage did.

**Import for the volume work.** Bookings and discharge updates arrive as files, so the import path is part of the product rather than a script beside it.

## Running it locally

You need Node 18 or newer, npm and a MongoDB connection string, or Docker.

```
cd backend && npm install && cp .env.example .env   # fill MONGODB_URI, JWT_SECRET, SMTP settings, admin seed
npm run dev                                          # API on http://localhost:5000

cd frontend && npm install && npm run dev            # app on http://localhost:3000
```

Set `NEXT_PUBLIC_API_URL` in the front end to the API base. The repository also carries a `docker-compose.yml` that brings both services up together.

## The code

The source is public: https://github.com/flowmarineeg/Flow-Marine
