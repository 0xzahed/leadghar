# LeadGhar

A lead pipeline for agencies and freelancers. It shows where each client stands, who needs a call today and how much the pipeline is worth.

## Features

- Kanban board with five stages: new, contacted, quoted, won and lost
- Follow-up dates with a list of leads that are due
- Notes on every lead
- Pipeline value in ৳

## Getting started

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/0xzahed/leadghar.git
cd leadghar
npm install
npm run dev
```

Open http://localhost:3000 and use the demo data button to fill the dashboard.

## Configuration

Everything is optional. To change a setting, create a `.env.local` file in the project root:

```bash
MONGODB_URI=mongodb://localhost:27017/leadghar
```

Without `MONGODB_URI` the app saves to a local file in `.data/`, which is git-ignored.

## API

| Route | Methods | Purpose |
|---|---|---|
| `/api/leads` | GET, POST, PATCH, DELETE | Manage leads and move them between stages |
| `/api/leads/touch` | POST, PATCH | Add a note, or set a follow-up date |
| `/api/followups` | GET | Due follow-ups and pipeline value |
| `/api/seed` | POST | Add demo data |

## Project structure

```text
app/       dashboard page and API routes
lib/       business rules, storage and database connection
models/    Mongoose schemas
```

## Good to know

- There is no login yet. Add authentication before putting real customer data in it or hosting it publicly.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Mongoose.
