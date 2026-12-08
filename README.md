# TransitOps — Fleet & Transport Command Center

🌍 **Live Demo:** [https://transitops-fsrh.onrender.com](https://transitops-fsrh.onrender.com/)

TransitOps is a demo transport management platform built with React, Vite, Framer Motion, and Express + SQLite. It features an interactive, glassmorphic dark interface for fleet operations, safety compliance, financial management, and dispatch monitoring. All data in it is sample data.

> The live demo runs on a free hosting tier, so the first page load can take a while if the server has been idle.

## 🚀 Key Features

* **Executive Operations Dashboard**: High-fidelity overview of active/available/in-maintenance vehicles, pending/active trips, driver statuses, and fleet utilization with dynamic color-coded hover glow animations.
* **Interactive Trip Management & Live Board**:
  * Dispatch sidebar forms (capacity check validation & automatic ETA calculation).
  * Expandable live card components showcasing complete timelines, cargo metrics, and linked resource assignments.
  * Action controls to complete or cancel trips with instant vehicle/driver state restoration.
* **Granular Role-Based Access Control (RBAC)**:
  * Security gates for roles: **Fleet Manager**, **Dispatcher**, **Safety Officer**, and **Financial Analyst**.
  * Restricts page locks and displays a customized Access Restricted screen with interactive switchers.
  * Read-Only limits for viewing panels without edit privileges (e.g. Dispatcher on Fleet, Safety Officer on Trips).
* **Vehicle Registry & Driver Management**: Integrated grids with registration filters, license expiry badges, and maintenance check status tracking.
* **Maintenance Operations Logs**: Wide-screen tabular layout linked to vehicle lookups, complete with status actions and dynamic query filters.
* **Fuel & Expense Tracking**: Orange-themed expense logs containing trip metrics, linked vehicle registrations, and status pill badges.
* **Reports & Analytics**: KPIs, costliest vehicle logs, and monthly revenue tracking with interactive hover tooltips in INR.
* **General Platform Settings**: General preferences (Depot Name, Currencies, Units) synced directly to local storage and dynamically updated across the layout (e.g. sidebar logos).

## 🛠 Tech Stack

* **Frontend**: React, Vite, TailwindCSS, Framer Motion, Lucide Icons.
* **Backend**: Node.js, Express, SQLite.

## 🔑 Demo Accounts

The database is seeded with four sample users, one per role. The login page also lists them under **Quick Demo (Autofill)**. The password of every sample user is `password123`.

| Role | Email |
|---|---|
| Fleet Manager | `manager@transitops.com` |
| Dispatcher | `RavenK@transitops.in` |
| Safety Officer | `safety@transitops.com` |
| Financial Analyst | `finance@transitops.com` |

## ⚙️ Installation & Running

Requires **Node.js 20.x**.

1. **Install dependencies**:
   ```bash
   npm install
   ```
2. **Start the development server** (runs both the express backend on port 5001 and Vite frontend concurrently):
   ```bash
   npm run dev
   ```
3. **Run the linter**:
   ```bash
   npm run lint
   ```
4. **Build for production**:
   ```bash
   npm run build
   ```
5. **Run the production build** (the Express server serves the built frontend from `dist/` together with the API):
   ```bash
   npm start
   ```

| Environment variable | Default | Purpose |
|---|---|---|
| `PORT` | `5001` | Port the Express server listens on |
| `DB_PATH` | `./database.sqlite` | Location of the SQLite database file |

## 🔌 API

| Endpoint | What it does |
|---|---|
| `GET /api/db` | Returns every table (users, vehicles, drivers, trips, maintenance, expenses, fuel) |
| `POST /api/save` | Replaces the content of every table with the state sent by the frontend |
| `POST /api/reset` | Clears every table and restores the sample data from `src/initialData.js` |

## ⚠️ This Is a Demo, Not a Production System

TransitOps was built to demonstrate the interface and workflow. Do not store real data in it.

* **Passwords are stored and sent in plain text.** `GET /api/db` returns the users table, passwords included, to anyone who can reach the server.
* **The API has no authentication.** Anyone who can reach the server can read, overwrite or reset all data.
* **Sign-in and role restrictions are checked in the browser only.** They shape what the interface shows; they are not a security boundary.
* **Data may not persist.** The SQLite file lives on the server's local disk, and the page also keeps a copy in the browser's local storage. On a host without a persistent disk the server's data returns to its initial state whenever the server is rebuilt.
