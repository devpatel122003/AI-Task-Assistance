# Development Guide

How to run, change, and deploy AI Task Assistant.

## Prerequisites

- **Node.js 18 or newer** and npm
- **A Cloudflare account** (the free plan works) with Workers AI available
- **Wrangler**, installed locally by `npm install` (no global install needed)

## Setup

```bash
git clone https://github.com/devpatel122003/AI-Task-Assistance.git
cd AI-Task-Assistance
npm install
npx wrangler login
```

`wrangler login` matters even for local work: the Workers AI binding always runs on Cloudflare's servers, so `wrangler dev` needs your account to reach it. In CI or other non-interactive shells, set a `CLOUDFLARE_API_TOKEN` environment variable instead.

## Running locally

```bash
npm run dev        # same as: npx wrangler dev
```

This starts the Worker at `http://localhost:8787`. The Durable Object and its storage run locally (data is kept under `.wrangler/`, which is git-ignored); only the AI calls go to Cloudflare.

### Frontend

`public/index.html` has the API address hard-coded:

```js
const API_URL = 'https://ai-task-assistant.devpatel-neu.workers.dev';
```

Change it to `http://localhost:8787` while developing, then either open the file directly in a browser or run:

```bash
npx wrangler pages dev public
```

Remember to set it back to your deployed Worker URL before deploying the frontend.

### Trying the API without the UI

```bash
# chat
curl -X POST http://localhost:8787/chat \
  -H "Content-Type: application/json" -H "X-User-Id: dev" \
  -d '{"message": "Add a task to water the plants"}'

# list tasks
curl http://localhost:8787/tasks -H "X-User-Id: dev"

# chat history
curl http://localhost:8787/history -H "X-User-Id: dev"
```

Use a fixed `X-User-Id` so your requests keep hitting the same Durable Object.

## Configuration (`wrangler.toml`)

| Setting                                    | Purpose                                                            |
| ------------------------------------------ | ------------------------------------------------------------------ |
| `name = "ai-task-assistant"`               | Worker name; also part of the `*.workers.dev` URL                  |
| `main = "src/index.js"`                    | Entry point                                                        |
| `compatibility_date`, `nodejs_compat`      | Runtime version and Node.js API compatibility                      |
| `[ai] binding = "AI"`                      | Exposes Workers AI as `env.AI`                                     |
| `[[durable_objects.bindings]]`             | Exposes the `TaskManager` namespace as `env.TASK_MANAGER`          |
| `[[migrations]] new_sqlite_classes`        | Registers `TaskManager` as a SQLite-backed Durable Object          |

No secrets or environment variables are required.

### Changing the model

The model is set in `src/task-manager.js`:

```js
await this.env.AI.run('@cf/meta/llama-3.3-70b-instruct-fp8-fast', { ... })
```

Any Workers AI chat model that accepts a `messages` array can be swapped in. Smaller models are faster and cheaper but follow the "JSON only" instruction less reliably, so expect the fallback path to run more often.

## Deploying

```bash
# Worker + Durable Object
npm run deploy

# Frontend (after setting API_URL to your Worker URL)
npx wrangler pages deploy public --project-name=ai-task-assistant
```

The first deploy applies the `v1` Durable Object migration automatically. If you rename or remove the `TaskManager` class later, add a new migration entry in `wrangler.toml` rather than editing `v1`.

## Debugging

`task-manager.js` logs each stage of a chat request:

- `Raw AI Response:` the full object from Workers AI
- `Extracted text:` the text pulled out of it
- `Parsed response:` the JSON after parsing
- `Parse error:` or `AI Error:` when a fallback was used

Locally these appear in the `wrangler dev` terminal. For a deployed Worker, stream them with:

```bash
npx wrangler tail
```

To reset a user's data locally, stop `wrangler dev` and delete the `.wrangler/` folder.

## Code style

The repo includes `.editorconfig` and `.prettierrc` (tabs, single quotes, semicolons, 140-character lines). To format:

```bash
npx prettier --write src public
```

## Tests

There is no automated test suite yet. Ideas for adding one (for example with `vitest` and `@cloudflare/vitest-pool-workers`) are in [LIMITATIONS.md](LIMITATIONS.md).
