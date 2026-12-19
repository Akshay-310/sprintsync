# SprintSync

A sprint board for small teams that **updates itself from GitHub pull requests**. Open a PR and the task card moves to *In Review*, mark it as a draft and it moves back to *In Progress*, merge it and the card moves to *Done*, with no manual dragging and a full history of who or what changed each task.

[![Deploy API](https://github.com/Akshay-310/sprintsync/actions/workflows/deploy-api.yml/badge.svg)](https://github.com/Akshay-310/sprintsync/actions/workflows/deploy-api.yml)

## Live demo

| | Link |
|---|---|
| Web app | https://sprintsync-zeta.vercel.app |
| API health check | https://sprintsync-api-akshay-fmfaaaf3awggecet.eastasia-01.azurewebsites.net/api/health |

- There is no demo account: open the web app and **register your own** (any email works, and nothing is verified).
- The demo runs on free hosting tiers. If nobody has used it for a while, the API and the database go to sleep, so **the first request can take up to a minute**. Open the health check link first to wake it up.
- Please don't enter personal or sensitive data in the demo.

## Why I built it

Teams usually track work on a board and do the work in GitHub, and the two drift apart: someone has to remember to move the card. Jira and Trello have GitHub integrations, so this isn't a gap in the market. I built SprintSync to learn how that kind of integration works under the hood: webhooks, signature verification, idempotent event handling, and keeping state correct when events arrive twice or out of order.

## Features

**Board and planning**
- Register and log in with JWT authentication (passwords hashed with bcrypt)
- Projects with members and roles (owner or member); people outside a project can't see it
- Sprints that move through Planned, Active, and Completed, with only one active sprint per project
- Tasks with auto-numbered keys (for example `SS-12`), story points, an assignee, and an optional sprint
- Drag-and-drop board with four columns (To Do, In Progress, In Review, Done) that updates instantly and rolls back if the server refuses the change
- A status history for every task, recording who or what made each change (a person or GitHub)

**GitHub integration**
- A webhook endpoint that checks the **HMAC-SHA256 signature** on every delivery
- **Duplicate-delivery protection**: a repeated delivery is ignored, using GitHub's unique delivery ID
- **Out-of-order protection**: an older event can't overwrite a newer one
- Pull requests are linked to tasks by the task key in the branch name, title, or description
- A task's status is **recomputed from the current state of all its linked pull requests**, so the result is the same whatever order events arrive in
- Every webhook delivery is logged with its outcome

### How pull requests move tasks

| Pull request state | Task status |
|---|---|
| Open and ready for review | In Review |
| Draft | In Progress |
| Merged | Done |
| Closed without merging | In Progress (needs another attempt) |

If a task has several pull requests, an open one keeps it In Review, and an abandoned (closed, unmerged) one doesn't block it from reaching Done.

## Architecture

```mermaid
flowchart LR
  U["Browser: React app (Vercel)"] -->|"REST + JWT"| A["Express API (Azure App Service)"]
  A -->|"Prisma"| D[("SQL Server (Azure SQL)")]
  G["GitHub: pull request events"] -->|"signed webhook"| A
```

## Tech stack

| Area | Technology |
|---|---|
| Frontend | React, TypeScript, Vite, TanStack Query, React Router, dnd-kit |
| Backend | Node.js, Express, TypeScript, Zod (input validation), JSON Web Tokens, bcryptjs, Helmet, CORS |
| Database | SQL Server (Docker locally, Azure SQL Database in production) with Prisma 7 and its SQL Server adapter |
| Testing | Vitest (25 unit tests) |
| Delivery | GitHub Actions, Azure App Service (API), Vercel (web app), Docker Compose (local database) |

## Project structure

```
sprintsync/
├── apps/
│   ├── api/                  Express API
│   │   ├── prisma/           Schema and migrations
│   │   └── src/
│   │       ├── modules/      auth, projects, sprints, tasks, github
│   │       ├── middleware/   auth, project membership, error handling
│   │       ├── db/           Prisma client setup
│   │       └── config.ts     Environment settings, validated at startup
│   └── web/                  React app (pages, components, API client)
├── .github/workflows/        Deploy pipeline
└── docker-compose.yml        Local SQL Server
```

## Run it locally

You need **Node.js 24 (LTS)**, **Git**, and **Docker Desktop**.

```bash
git clone https://github.com/Akshay-310/sprintsync.git
cd sprintsync
npm install
```

**1. Start the database.** Create a `.env` file in the project root:

```
MSSQL_SA_PASSWORD=ChooseAStrongPassword1
```

Use at least 8 characters with upper case, lower case, and a digit, and avoid `;` `{` `}` `=`. Then run `docker compose up -d`.

**2. Configure the API.** Create `apps/api/.env`, using the same password:

```
PORT=4000
JWT_SECRET=a-long-random-string-of-at-least-16-characters
CORS_ORIGIN=http://localhost:5173
DB_HOST=localhost
DB_PORT=1433
DB_USER=sa
DB_PASSWORD=ChooseAStrongPassword1
DB_NAME=sprintsync
DATABASE_URL="sqlserver://localhost:1433;database=sprintsync;user=sa;password=ChooseAStrongPassword1;encrypt=true;trustServerCertificate=true"
```

**3. Create the tables and generate the Prisma client** (the client isn't stored in Git):

```bash
cd apps/api
npx prisma migrate dev
npx prisma generate
```

**4. Start the API and the web app** in two terminals:

```bash
# terminal 1
cd apps/api
npm run dev          # http://localhost:4000

# terminal 2
cd apps/web
npm run dev          # http://localhost:5173
```

The web app talks to the API through Vite's dev proxy, so no frontend settings are needed locally. For a deployed web app, set `VITE_API_URL` to the API's address.

> Prisma is pinned to version 7.10.0 on purpose. Don't upgrade to the 8.x release candidates without checking the SQL Server setup.

## Connect a GitHub repository

1. Log in and note your project's id. Then send `POST /api/projects/{projectId}/github` with your token and the body `{"repoFullName": "owner/repo"}`. The response contains a `webhookSecret`. Only the project owner can do this, and sending it again creates a new secret.
2. In the GitHub repository, open **Settings, Webhooks, Add webhook** and set:
   - **Payload URL:** `https://<your-api>/api/github/webhook`
   - **Content type:** `application/json`
   - **Secret:** the `webhookSecret` from step 1
   - **Events:** only **Pull requests**
3. Put a task key in your branch name or pull request title (for example `feature/SS-12-login-page`). The task moves as the pull request changes.

When running locally, GitHub can't reach `localhost`, so forward webhooks through a tunnel such as [smee.io](https://smee.io). The webhook was developed and verified this way against a real GitHub repository.

## API overview

All routes under `/api/projects` need a `Bearer` token. Project routes return 404 to people who aren't members.

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/health` | Health check |
| POST | `/api/auth/register`, `/api/auth/login` | Create an account, log in |
| GET | `/api/auth/me` | Current user |
| GET, POST | `/api/projects` | List and create projects |
| GET | `/api/projects/:projectId` | Project details and members |
| POST | `/api/projects/:projectId/members` | Add a member by email (owner only) |
| GET, POST | `/api/projects/:projectId/sprints` | List and create sprints |
| PATCH | `/api/projects/:projectId/sprints/:sprintId/status` | Start or complete a sprint |
| GET, POST | `/api/projects/:projectId/tasks` | List (filter by sprint, status, assignee) and create tasks |
| GET, PATCH | `/api/projects/:projectId/tasks/:number` | Read and edit a task |
| PATCH | `/api/projects/:projectId/tasks/:number/status` | Change a task's status |
| GET | `/api/projects/:projectId/tasks/:number/history` | Status history |
| GET, POST | `/api/projects/:projectId/github` | Show or create the repository link |
| GET | `/api/projects/:projectId/github/events` | Recent webhook deliveries and outcomes |
| POST | `/api/github/webhook` | GitHub webhook receiver (signature-verified) |

## Testing and deployment

```bash
npm run typecheck --workspace api
npm test --workspace api
```

The tests cover the pull-request-to-status rules and the signature verification. On every push to `main`, a GitHub Actions workflow installs dependencies, generates the Prisma client, type-checks, runs the tests, applies database migrations, and deploys the API to Azure App Service. The web app deploys from the same repository through Vercel.

## Design decisions

- **Status from state, not events.** A task's status is computed from all its linked pull requests each time, so duplicate or out-of-order deliveries can't leave it wrong.
- **Idempotent webhook.** Each delivery's unique ID is stored with a unique constraint, so a retry is harmless.
- **Raw body for signatures.** The webhook route reads the request body as raw bytes before any JSON parsing, because the signature is computed over the exact bytes GitHub sent.
- **Transactions.** Task numbering and status changes run inside database transactions, so two people creating tasks at the same moment can't get the same key.
- **Shared status-change function.** The board and the webhook use the same code to change a status and write the history, so both leave the same audit trail.
- **SQL Server specifics.** Statuses are stored as text and validated in code, because Prisma doesn't support enums on SQL Server, and some relations use `NoAction` to avoid SQL Server's "multiple cascade paths" restriction.

## Limitations and roadmap

- The free hosting tiers sleep when idle, so the first request after a pause is slow.
- The board doesn't sync live between browsers yet (planned with Socket.IO), so refresh to see changes made by others.
- Members can only be added through the API for now, not the web app.
- The API currently runs TypeScript directly with `tsx`. A compiled production build is a planned improvement.
- Planned features: burndown and velocity charts, and a pull-request risk score.
- Before real use, the setup would need hardening: tighter database network rules, secret rotation, and rate limiting.

<!--
SCREENSHOTS: add images to docs/screenshots/, then remove the comment markers around this section.

## Screenshots

![Board](docs/screenshots/board.png)
![Webhook delivery log](docs/screenshots/webhook-events.png)
-->

## Author

**Akshay Kumar**, Computer Science student (AI and Data Science), Karachi, Pakistan.
GitHub: [Akshay-310](https://github.com/Akshay-310)