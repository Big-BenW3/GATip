# GATip

The web app for **Gods Love Trading (GAT)**, a trading and arbitrage platform. Users sign up, fund a multi-currency wallet and trade across forex, futures and arbitrage from one dashboard. Admins manage users and the system from a separate panel.

The app lives in [`GAT/GAT-Frontend`](GAT/GAT-Frontend). Its own [README](GAT/GAT-Frontend/README.md) has the full setup guide.

## What it does

- **Accounts:** register, log in, reset your password and edit your profile. Sessions use JWT tokens, and an idle timer logs inactive users out.
- **Dashboard:** your balances, trading activity and portfolio at a glance.
- **Wallet:** deposits (with receipt upload), withdrawals, transfers and transaction history.
- **Trading modes:** Forex, Futures and an Arbitrage scanner that lists opportunities and lets you place an arbitrage trade.
- **Admin panel:** a separate admin login for managing users and the system.
- **Light and dark themes**, and a layout that works on phones.

## Tech stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui and Radix UI, React Query, Wouter and React Hook Form
- **Server:** Express with Passport, Drizzle ORM and PostgreSQL (Neon)
- **Deploy:** Dockerfile and Vercel config included

## Run it locally

Requires Node.js 18 or newer and a PostgreSQL database.

```bash
cd GAT/GAT-Frontend
npm install
```

Create a `.env` file in `GAT/GAT-Frontend` with these values:

```env
VITE_BACKEND_URL=<address of the GAT API>
DATABASE_URL=<postgres connection string>
PORT=5000
NODE_ENV=development
```

Then start it:

```bash
npm run dev
```

The app runs at [http://localhost:5000](http://localhost:5000).

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server with hot reload |
| `npm run build` | Build the client and bundle the server |
| `npm run start` | Run the production build |
| `npm run check` | Type-check the project |
| `npm run db:push` | Push the Drizzle schema to the database |
