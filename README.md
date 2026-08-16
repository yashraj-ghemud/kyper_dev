<p align="center">
  <img src="./.github/readme-assets/signal.gif" alt="Animated signal / product visual for kyper_dev" width="100%" />
</p>

<h1 align="center">kyper_dev</h1>

<p align="center"><strong>A Next.js + TypeScript monorepo that runs an autonomous code-generation agent (frontend + Socket.IO agent microservice).</strong></p>

<p align="center"><code>REPO//SIGNAL</code> · <code>SIGNAL / PRODUCT</code> · <code>LOOPING README EXPERIENCE</code></p>

## Live signal

| Lens | Readout |
| --- | --- |
| Portfolio lane | **SIGNAL / PRODUCT** |
| Code surface | **107** tracked files observed |
| Primary materials | **React TSX, Markdown, JavaScript, TypeScript** |
| Verification | **0** test-related files observed |

> A moving scan of the project surface. The animated frame above is a lightweight visual signature; the sections below remain the source of truth for implementation details.

## Motion map

`SIGNAL` → `SHAPE` → `RELEASE`

Use the animated banner as the first signal, then move into the implementation dossier. The recommended next step is to verify the documented setup command against the repository scripts before extending the project.

<details open>
<summary><strong>Open the full project dossier</strong></summary>

## Overview
Kyper Dev (aka DevAgent AI) is a monorepo containing a Next.js frontend and a Socket.IO-based agent microservice under mini-services/agent-service. The agent uses OpenRouter-backed models to generate project files, persists API keys and generated projects via Prisma, and streams live updates to the UI. The repository includes deployment manifests and helper scripts for Render.

## What it does
- Provides a web UI to describe projects in natural language and view generated project files and previews.
- Runs an autonomous backend agent that:
  - Calls OpenRouter models to generate full project code (HTML/CSS/JS, etc.).
  - Streams generation progress and terminal logs to the frontend over Socket.IO.
  - Rotates and tracks multiple OpenRouter API keys.
  - Persists generated projects and API key metadata via Prisma and a file-based SQLite DB by default.
- Stores example generated outputs under generated-projects/.

## Key capabilities
- Autonomous project generation via system prompts in mini-services/agent-service.
- API key rotation and usage tracking (loadApiKeys, rotateKey, incrementKeyUsage logic present).
- Real-time streaming and events via Socket.IO between frontend and agent service.
- Project persistence and history using Prisma with a file SQLite DB default.
- Multiple deployment and startup scripts and a Render manifest (render.yaml).

## Technology
- Next.js 16, React 19, TypeScript 5
- Tailwind CSS 4, shadcn/ui
- Socket.IO (socket.io, socket.io-client)
- Prisma ORM with SQLite (file-based DB by default)
- OpenRouter API for model calls
- Zustand, framer-motion, react-query, radix-ui, zod, uuid, sharp
- Node.js (some scripts reference Bun)

(The above stack items are present in package.json and repository manifests.)

## Repository structure
Top-level highlights (selected):
- .env.example
- DEPLOYMENT.md, DEPLOYMENT_CHECKLIST.md, RENDER_QUICK_START.md
- README.md (this file)
- render.yaml (Render deployment manifest)
- package.json (scripts and dependencies)
- prisma/ (Prisma-related files — schema.prisma not present in supplied excerpts)
- mini-services/agent-service/ (agent microservice entrypoints and helpers)
  - mini-services/agent-service/index.js
  - mini-services/agent-service/index.ts
  - mini-services/agent-service/agent-server.js
  - mini-services/agent-service/agent-simple.js
- generated-projects/ (example outputs)
- src/ (Next.js frontend source)
- server.js, start.sh, start-render.sh, start-agent-render.sh, build.sh
- components.json, next.config.ts, tsconfig.json

For a complete file map inspect the repo tree in your local clone or on GitHub.

## Getting started
The repository includes several npm scripts and Render manifests. Relevant scripts shown in package.json:
- dev — next dev -p 3000 (development)
- build — prisma generate && next build
- start — next start -p ${PORT:-3000}
- start:production — node server.js
- start:render — runs start-render.sh
- postbuild — node copy-standalone.js
- db:push, db:generate, db:migrate, db:reset — Prisma database commands
- lint — eslint .

The repo also includes shell helpers and Render start scripts at the top level (start.sh, start-render.sh, start-agent-render.sh) and a Render manifest (render.yaml) that defines environment variables and start commands for two services (frontend and agent service).

Note: The repository excerpts do not include an explicit, full step-by-step setup or the Prisma schema file. See “Configuration” below for where to inspect configuration and env vars.

## Configuration
- Environment variables (from render.yaml evidence):
  - NODE_VERSION
  - DATABASE_URL (e.g., file:./db/custom.db or file:../../db/custom.db)
  - NEXT_PUBLIC_AGENT_SERVICE_URL (example value shown in render.yaml)
  - NODE_ENV
  - PORT (agent service)
- Database:
  - Prisma is used; many scripts reference prisma generate / db commands.
  - The repository appears configured by default to use a file-based SQLite DB (file:./db/custom.db). A hard-coded developer path is present in one agent file (file:/home/z/my-project/db/custom.db).
  - The prisma/schema.prisma file is not shown in the supplied excerpts, so DB models and migrations cannot be confirmed from the provided evidence.

Where to inspect configuration and manifests:
- package.json — scripts and dependencies.
- render.yaml — deployment services, envVars, and startCommand entries.
- mini-services/agent-service/index.js and index.ts — agent service startup and DATABASE_URL usage.
- src/lib/db.ts (referenced in audit) and prisma/ directory for Prisma-related files.
- .env.example — example env file present but contents not shown in provided excerpts.

## Development and quality notes
- Linting available via npm run lint.
- No automated tests or test files were detected in the supplied repository excerpts.
- Several agent-service files appear duplicated or divergent (index.js, index.ts, agent-server.js, agent-simple.js); contributor attention needed to consolidate canonical entrypoint.
- Some agent-service files in the supplied excerpts are truncated and reference a streaming helper streamResponse that is not present in the excerpts — streaming functionality may be incomplete until that helper is restored.
- Prisma schema (prisma/schema.prisma) and migrations are not present in the supplied evidence, so db:* scripts may require schema to be present to run successfully.
- TypeScript configuration in the repo shows strict:true alongside noImplicitAny:false in the audit — reviewers should verify TypeScript settings in tsconfig.json.

## Safety and responsible use
- Socket.IO servers in the agent service are configured with CORS origin: "*" in the provided files; no socket authentication is visible in the supplied excerpts — this allows connections from any origin and is a potential abuse vector.
- API keys for OpenRouter are persisted to the database in plaintext in the current code excerpts; no encryption-at-rest or access controls are evident in the provided files.
- No rate-limiting or explicit abuse protection for socket endpoints is shown.
- Hard-coded filesystem DB paths (including a developer-specific path) are present in some files and should be addressed for safe deployments.

Contributors working with this repository should treat persisted API keys and DB files as sensitive and avoid committing real keys into the repo.

## Contributing
- If you want to contribute, inspect these key locations first to understand behavior and configuration:
  - package.json (scripts and deps)
  - render.yaml (service definitions and envVars)
  - mini-services/agent-service/* (agent entrypoints and key-rotation logic)
  - generated-projects/ (sample outputs)
  - prisma/ (Prisma-related files)
  - src/ (frontend)
- Open issues or PRs to:
  - Restore/move the missing streamResponse helper used by the agent.
  - Consolidate and document the canonical agent-service entrypoint.
  - Add or commit the Prisma schema and migration files so db scripts operate predictably.
  - Harden Socket.IO CORS and add authentication for socket connections.
  - Replace hard-coded DB paths with environment-configured DATABASE_URL.

There is no explicit CONTRIBUTING.md in the supplied excerpts; standard GitHub flow (fork → branch → PR) is the suggested approach for contributions.

</details>

---

<p align="center"><sub>README motion system · visual layer by RepoSignal · implementation details remain project-specific</sub></p>
