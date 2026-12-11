# Overseer

Overseer is a human-in-the-loop AI agent workspace. It lets a user enter a
goal, watch the agent's progress, review recorded activity, and approve or
reject actions before the agent continues.

The website includes a public landing page and an agent control center.

## What the website does

- Accepts an agent goal written in plain language.
- Starts an AI agent run and records each step as an activity trace.
- Displays recent runs, their status, and the latest event.
- Presents actions that require human approval with the proposed parameters.
- Allows an operator to approve or reject a pending action.
- Stores run history locally with SQLite.
- Includes a read-only mode for public deployments so visitors can view runs
  and traces without starting runs or approving actions.

Overseer is a development prototype. Web search is simulated, and email
sending is simulated rather than sent to a real provider.

## Built with

- **React** for the homepage and dashboard interface
- **TypeScript** for the frontend and backend
- **Vite** for the frontend development server and production build
- **Node.js** for the application server and HTTP routing
- **OpenAI API** for AI agent responses
- **SQLite** through `better-sqlite3` for persistent local run traces
- **HTML and CSS** for the responsive interface
- **Render** for the public website/API deployment
- **Vercel** as an optional frontend deployment option
- **npm** for dependencies and project scripts

## Main pages

- `/` - Homepage with an overview of the workflow and features
- `/dashboard` - Agent control center for goals, run history, traces, and
  approval requests
- `/api/health` - API health check

## Run locally

Requirements:

- Node.js 22.12 or newer
- npm
- An OpenAI API key with available API usage

A ChatGPT subscription does not include OpenAI API credits.

1. Install dependencies:

   ```sh
   npm install
   ```

2. Create the environment file:

   ```sh
   cp .env.example .env
   ```

   On Windows PowerShell:

   ```powershell
   Copy-Item .env.example .env
   ```

3. Add your API key to `.env`:

   ```dotenv
   OPENAI_API_KEY=your-openai-api-key
   PORT=3001
   ```

4. Start the development servers:

   ```sh
   npm run dev
   ```

5. Open:

- Homepage: http://localhost:5173
- Dashboard: http://localhost:5173/dashboard

Vite serves the React frontend on port `5173` and proxies API requests to the
Node.js server on port `3001`. The server loads `.env` automatically.

## Production build

```sh
npm run build
npm start
```

The production server serves the homepage, dashboard, frontend assets, and API
at http://localhost:3001.

Useful commands:

```sh
npm run typecheck
npm test
```

## Public deployment

A public deployment can run in read-only mode. In this mode, visitors can
browse the homepage, dashboard, run history, and activity traces, but cannot
start agent runs or approve actions. This prevents the public website from
making paid OpenAI API requests.

The repository includes `render.yaml` for Render and `vercel.json` for an
optional Vercel frontend with a Render API.

## API overview

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Check server health |
| `GET` | `/api/tasks` | List recent agent runs |
| `POST` | `/api/tasks` | Start a run with `{"goal":"Your task"}` |
| `GET` | `/api/tasks/:taskId/trace` | Retrieve a run's activity trace |
| `GET` | `/api/approvals` | List actions awaiting approval |
| `POST` | `/api/approvals/:taskId/:step` | Submit an approve or reject decision |

## Current limitations

- The agent uses `gpt-4o-mini` and requires a working OpenAI API key.
- Live web search is not connected.
- Live email sending is not connected.
- Pending approvals and simulated email drafts are held in memory and do not
  survive a server restart.
- Public run history is visible to all visitors.
- The local or public deployment does not provide individual user accounts.
