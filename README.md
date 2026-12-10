# Flowboard

A visual workflow editor that validates, runs and explains every decision.

https://github.com/user-attachments/assets/a6126691-0d6b-45ba-af53-8ce54ebb2af0



**Live demo:** https://flowboard-five-tau.vercel.app/

The first request can take up to a minute, because the free-tier backend sleeps when idle.

## What it does

- Describe a workflow in one sentence and have AI build it, checked and laid out for you
- Build workflows on a canvas with Trigger, Action, Condition, Delay and End nodes
- Undo and redo canvas changes with Ctrl+Z and Ctrl+Shift+Z
- Validate a workflow before running it (missing connections, unreachable ends, incomplete branches)
- Run a workflow and watch the path light up as it executes
- Every Condition explains its decision in plain words, for example: `status is "pending", which does not equal "active". Took NO.`
- Edit sample data to send the same workflow down a different path
- Save sample data as scenarios with the End each should reach, run them all at once, and see which Condition branches no scenario takes
- Manage workflows from a dashboard with previews, search, duplicate and delete
- Unsaved changes protection when you leave the editor or close the tab

## Try it

1. Open the live demo and click **Start from demo**
2. Click **Run workflow** and watch it take the YES path
3. Open **Test data**, change the sample data to `{"status": "pending"}` and run again to see the NO path
4. In the same panel, click **Run all** under Scenarios. Delete one scenario and run again to see the untested branch turn dashed red

## Tech stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, React Flow, React Router, Motion
- **Backend:** Node.js, Express, Prisma 7, Groq (AI generation)
- **Database:** PostgreSQL (Neon)
- **Hosting:** Vercel (frontend), Render (API)

## How it works

- `src/execution/executeWorkflow.ts` walks the graph from the Trigger, evaluates each Condition against the sample data, follows the matching branch and records a plain-language explanation for every step
- `server/src/generateWorkflow.ts` sends the description to Groq and requires the reply in a fixed step-and-link format. The reply is checked with the same rules as a hand-built workflow, and the AI gets one chance to fix any problems before the workflow is saved
- `src/execution/validateWorkflow.ts` checks the graph before every run, and a workflow with validation issues does not run
- `src/execution/runScenarios.ts` runs every saved scenario through the same engine with the pauses switched off, compares the End each one reached with the End it expected, and reports the Condition branches that were never taken
- Running state is shown through display-only copies of the nodes and edges, so highlighting a node never marks the workflow as having unsaved changes
- Delays are shortened to at most 1.5 seconds during test runs, so a demo does not wait for hours

## Project structure

```
flowboard/
├── src/
│   ├── components/
│   │   ├── editor/       FlowEditor, its toolbar and panels, and the run and unsaved-changes hooks
│   │   ├── nodes/        Node components built on a shared NodeShell
│   │   ├── workflows/    Dashboard page
│   │   └── ConfirmDialog.tsx
│   ├── data/             Demo workflow
│   ├── execution/        Validation and run engine, with their tests
│   └── types/
├── server/
│   ├── prisma/           Schema and migrations
│   └── src/server.ts     REST API
└── mcp-server/           MCP server that lets an AI assistant list, validate and run workflows
```

## Run it locally

```bash
git clone https://github.com/Liciacodes/flowboard.git
cd flowboard
npm install
npm run dev
```

In a second terminal, set up the API:

```bash
cd server
npm install
```

Create `server/.env`:

```
DATABASE_URL=your_postgres_connection_string
GROQ_API_KEY=your_groq_api_key
```

Any PostgreSQL database works. On Neon, use the pooled connection string (its host contains `-pooler`) for `DATABASE_URL`, and run migrations with the direct one, as described below.

`GROQ_API_KEY` is only needed for the AI box. A free key is available at console.groq.com, and everything else works without it.

Then run:

```bash
npx prisma migrate deploy
npm run dev
```

Prisma migrations need a direct connection, not a pooled one. On Neon, give the direct string for that one command only. An environment variable that is already set takes priority over `server/.env`:

```bash
DATABASE_URL="your_direct_connection_string" npx prisma migrate deploy
```

The frontend runs on `http://localhost:5173` and the API on `http://localhost:5000`. To point the frontend at a different API, set `VITE_API_URL`.

## Tests

```bash
npm test
```

The validation and execution logic are covered by unit tests written with Vitest. `npm run lint` checks the code with ESLint.

## API

| Method | Route | Description |
| --- | --- | --- |
| GET | `/api/workflows` | List workflows |
| POST | `/api/workflows` | Create a workflow |
| POST | `/api/workflows/generate` | Build a workflow from a description, limited to 10 an hour per visitor |
| GET | `/api/workflows/:id` | Get one workflow, by its id or the first 8 characters of it |
| PATCH | `/api/workflows/:id` | Update a workflow |
| DELETE | `/api/workflows/:id` | Delete a workflow |
| POST | `/api/workflows/:id/duplicate` | Duplicate a workflow |

## What I learned

- Keeping runtime state separate from saved state. Highlighting a running node must not count as an edit, so the editor renders display-only copies of the nodes and edges.
- Validating a graph. Checking that every branch of a workflow can reach an End node needed a depth-first search with a separate visited set for each path, otherwise valid branching workflows were reported as broken.
- Detecting unsaved changes by comparing normalised snapshots, with React Flow's selection and measurement fields stripped out first.
- Deployment details. A file name that differs only in letter case works on Windows but fails on Linux, and a free-tier server needs a clear loading state while it wakes up.

## Roadmap

- Run history saved to the database
- JSON export and import
- Workflow templates
