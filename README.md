# Traveloop

**Traveloop** is a client-side React + Vite travel planning, itinerary building, budgeting, and expense tracking web application. Users can sign in or create an account, plan multi-city trips, track budgets and packing lists, keep a trip journal, inspect itemized travel invoices, and switch to an Admin Panel for cross-user analytics—all persisted locally in browser `localStorage`.

---

## Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Authentication & Admin Access](#authentication--admin-access)
- [LocalStorage Persistence](#localstorage-persistence)
- [Implementation Notes](#implementation-notes)

---

## Features

### Traveler Workspace
- **Dashboard:** Personalized welcome hero, trip KPI cards (Total Trips, Upcoming, Cities Planned, Budget Allocated), upcoming trip previews, recommended destinations, and quick actions.
- **My Trips & Itinerary Builder:** Create, edit, and delete trips; add city stops with stay durations; attach curated activities across *Culture*, *Food*, *Adventure*, *Relaxation*, and *Shopping*; and view a stop-by-stop timeline.
- **Explore Destinations:** Browse and filter 8 curated destinations (*Paris, Tokyo, Bali, New York, Santorini, Dubai, Barcelona, Maldives*) by name, country, or tag (*Romantic, Cultural, Tropical, Urban, Scenic, Luxury, Art, Beach*).
- **Expenses & Invoices:** Automatically seeds 1–3 deterministic invoices per trip (`INV-<tripId>-<n>`) with line items (*Transport, Accommodation, Food, Tours, Fees, Misc*), subtotal, tax, discount, and grand total. Supports searching by invoice ID or place, filtering by payment status (*All / Paid / Unpaid*), sorting by date/amount/status, viewing itemized invoice details, and viewing category spending breakdowns.
- **Budget & Analytics:** Per-trip budget utilization progress bar, estimated cost vs. remaining budget, cost-per-day calculation, cost-by-city breakdown, category breakdown, and city bar chart.
- **Packing Checklist:** Pre-loaded essentials across *Documents*, *Electronics*, *Health*, and *Clothing* with category tabs, completion progress bar, custom item creation, removal, and reset.
- **Trip Journal:** Create and manage dated journal notes scoped to individual trips.
- **Share Itinerary:** Preview a read-only itinerary summary and copy a shareable link (`https://traveloop.app/share/<tripId>`).
- **Profile & Theme:** Edit profile details, upload a profile photo, switch between Light and Dark themes, and log out.

### Admin Panel
- **Manage Users:** Inspect registered users and their planned trips.
- **Popular Cities & Popular Activities:** View aggregated rankings of top cities and activities across all users.
- **User Trends & Analytics:** Cross-user trip and activity insights derived from `traveloop-users-trips`.

---

## Project Structure

```text
odoo/
├── TODO.md                         # Feature checklist for the Expenses & Invoices module
├── README.md                       # Root project documentation
└── traveloop-app/                  # React + Vite application
    ├── public/
    │   ├── favicon.svg
    │   └── icons.svg
    ├── src/
    │   ├── assets/                 # Static image assets (hero.png, react.svg, vite.svg)
    │   ├── App.jsx                 # Main app shell, auth, admin panel, and core pages
    │   ├── ExpensesPage.jsx        # Expenses & Invoices page + InvoiceDetail view
    │   ├── ExpenseDashboard.jsx    # Standalone expense dashboard component (HTML/print export & SVG pie chart)
    │   ├── App.css                 # Application styles
    │   ├── index.css               # Base styles
    │   └── main.jsx                # React DOM entry point
    ├── eslint.config.js            # ESLint configuration
    ├── index.html                  # HTML entry template
    ├── package.json                # Dependencies and npm scripts
    ├── package-lock.json
    ├── README.md                   # Vite + React template readme
    └── vite.config.js              # Vite configuration
```

---

## Tech Stack

- **Framework:** React `^19.2.5`, React DOM `^19.2.5`
- **Build Tool:** Vite `^8.0.10` with `@vitejs/plugin-react` `^6.0.1`
- **Linting:** ESLint `^10.2.1` (`@eslint/js`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh`)
- **State & Storage:** React Hooks + Browser `localStorage` (no backend server required)
- **Styling:** Custom CSS variables & embedded light/dark theme styles

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ or v20+ recommended for Vite 8)
- **npm**

### Installation & Running Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Gopal03-suri/Traveloopxoddo.git
   cd Traveloopxoddo/traveloop-app
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open the local URL printed by Vite in your browser (typically `http://localhost:5173`).

---

## Available Scripts

Run inside `traveloop-app/`:

| Command | Description |
|---|---|
| `npm run dev` | Starts the Vite development server with HMR |
| `npm run build` | Builds the production bundle into `dist/` |
| `npm run lint` | Runs ESLint across the project |
| `npm run preview` | Previews the production build locally |

---

## Authentication & Admin Access

Authentication is handled client-side in `AuthPage` (`traveloop-app/src/App.jsx`):

- **Standard User:** Sign up with your name, valid email, optional profile photo, and password (minimum 6 characters), or sign in with any username/email and a 6+ character password.
- **Admin Panel:** Sign in with the built-in admin credentials:
  - **Email:** `admin123@gmail.com`
  - **Password:** `123456`

---

## LocalStorage Persistence

All application state is persisted locally in the browser under these keys:

| Key | Purpose |
|---|---|
| `traveloop-user` | Currently signed-in traveler profile |
| `traveloop-admin-auth` | Active admin session state |
| `traveloop-trips` | Trips array for the active user |
| `traveloop-users-trips` | Map of `email -> trips[]` for per-user persistence and admin analytics |
| `traveloop-packing` | Packing checklist items |
| `traveloop-notes` | Trip journal entries |
| `traveloop-dark` | Dark mode preference (`true` / `false`) |

---

## Implementation Notes

- **Expenses Module:** `App.jsx` currently renders `ExpensesPage` (`traveloop-app/src/ExpensesPage.jsx`), where invoice download, PDF export, and "Mark as paid" actions use local component state/placeholder alerts. An enhanced `ExpenseDashboard` component (`traveloop-app/src/ExpenseDashboard.jsx`) is also included in the repository with HTML invoice download, browser print/PDF export, an SVG pie chart, and a trip-update callback (`onTripsUpdate`), ready to be wired into `App.jsx` if needed.
- **Roadmap:** See [TODO.md](TODO.md) for the remaining expense-section integration and testing checklist.
