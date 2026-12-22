# AI Task Assistant

A chat-based to-do list that runs on Cloudflare's edge. You type plain sentences like "add a high priority task to call the bank", a Llama 3.3 model on Workers AI turns them into task actions, and each user's tasks and chat history are kept in their own Durable Object.

[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/workers/)
[![Workers AI](https://img.shields.io/badge/Workers%20AI-Llama%203.3%2070B-0051C3)](https://developers.cloudflare.com/workers-ai/)
[![Durable Objects](https://img.shields.io/badge/State-Durable%20Objects-6E40C9)](https://developers.cloudflare.com/durable-objects/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Live demo:** [ai-task-assistant.pages.dev deployment](https://63f15482.ai-task-assistant.pages.dev) &nbsp;·&nbsp; **API:** `https://ai-task-assistant.devpatel-neu.workers.dev`

---

## Contents

- [What it does](#what-it-does)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Quick start](#quick-start)
- [Deploying](#deploying)
- [API at a glance](#api-at-a-glance)
- [Known limitations](#known-limitations)
- [Documentation](#documentation)
- [License](#license)

## What it does

- **Chat to manage tasks.** Add, complete, and list tasks by typing normal sentences instead of filling in forms.
- **LLM with a rule-based backup.** The model is asked to reply in a fixed JSON shape. If it returns something that is not valid JSON, or the AI call fails, the server falls back to simple keyword matching ("add", "create", "done", "show", ...) so the app still responds.
- **Per-user state.** Every user ID maps to its own Durable Object, which stores that user's task list and the last 50 chat messages.
- **Context-aware replies.** Each request sends the model the current task list and the last 10 messages, so follow-ups like "what's left?" make sense.
- **Single-page UI.** A plain HTML/CSS/JS page (no framework, no build step) with a chat panel and a task panel color-coded by priority.

Things you can type:

```text
Add a task to buy groceries
Create a high priority task for the client meeting
What are my tasks?
Mark the groceries task as done
```

## How it works

```mermaid
flowchart LR
    UI["Browser<br/>public/index.html<br/>(Cloudflare Pages)"]
    W["Worker<br/>src/index.js<br/>CORS + routing"]
    DO["Durable Object<br/>TaskManager<br/>src/task-manager.js"]
    S[("DO storage<br/>tasks, chatHistory")]
    AI["Workers AI<br/>llama-3.3-70b-instruct-fp8-fast"]

    UI -- "POST /chat, GET /tasks<br/>X-User-Id header" --> W
    W -- "idFromName(userId)" --> DO
    DO <--> S
    DO -- "system prompt + last 10 messages" --> AI
    AI -- "JSON {reply, action, taskData}" --> DO
```

1. The browser sends the message to the Worker with an `X-User-Id` header.
2. The Worker picks the Durable Object for that user (`idFromName(userId)`) and forwards the request. Because one object owns one user's data, there are no cross-user race conditions to manage.
3. `TaskManager` builds a system prompt that lists the user's current tasks and tells the model to answer only with JSON: a `reply` to show the user plus an `action` (`add`, `update`, `delete`, or `none`) and its `taskData`.
4. The response is cleaned (code fences stripped, first `{...}` block extracted) and parsed. If that fails, keyword matching takes over.
5. The action is applied to storage, the reply is saved to history, and the updated task list is returned so the UI can redraw.

A longer walkthrough with the request lifecycle and data model is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Project structure

```text
.
├── src/
│   ├── index.js           # Worker entry: CORS, user-ID routing to the Durable Object
│   └── task-manager.js    # TaskManager Durable Object: /tasks, /chat, /history, LLM + fallback logic
├── public/
│   └── index.html         # Frontend: chat + task list (deployed to Cloudflare Pages)
├── docs/                  # Architecture, API reference, development guide, limitations
├── wrangler.toml          # Worker config: AI binding, Durable Object binding, migrations
└── package.json           # npm scripts (dev, deploy) and the wrangler dev dependency
```

## Quick start

**Prerequisites:** Node.js 18+, a free [Cloudflare account](https://dash.cloudflare.com/sign-up), and Workers AI enabled on it.

```bash
git clone https://github.com/devpatel122003/AI-Task-Assistance.git
cd AI-Task-Assistance
npm install
npx wrangler login   # Workers AI always runs remotely, so local dev needs your account
npm run dev          # Worker on http://localhost:8787
```

The frontend calls the deployed Worker by default. To point it at your local Worker, change `API_URL` near the top of the `<script>` block in `public/index.html`:

```js
const API_URL = 'http://localhost:8787';
```

Then open `public/index.html` in a browser, or serve the folder:

```bash
npx wrangler pages dev public
```

You can also talk to the API directly:

```bash
curl -X POST http://localhost:8787/chat \
  -H "Content-Type: application/json" \
  -H "X-User-Id: alice" \
  -d '{"message": "Add a high priority task to finish the report"}'
```

More detail, including debugging tips, is in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Deploying

```bash
# 1. Deploy the Worker (API + Durable Object)
npm run deploy

# 2. Set API_URL in public/index.html to your Worker's URL, then deploy the frontend
npx wrangler pages deploy public --project-name=ai-task-assistant
```

## API at a glance

All routes accept an optional `X-User-Id` header (default `demo-user`) that selects whose data you are working with.

| Method | Path       | What it does                                                        |
| ------ | ---------- | ------------------------------------------------------------------- |
| `POST` | `/chat`    | Send `{ "message": "..." }`; returns `{ reply, action, tasks }`     |
| `GET`  | `/tasks`   | List the user's tasks                                               |
| `POST` | `/tasks`   | Directly `add`, `update`, or `delete` a task without the LLM        |
| `GET`  | `/history` | Last 50 chat messages for the user                                  |

Full request and response shapes are in [docs/API.md](docs/API.md).

## Known limitations

This started as a short assignment project, and some edges are rough. The main ones:

- **No authentication.** The user ID is whatever the client sends in `X-User-Id`, and CORS allows any origin.
- **Tasks don't survive a page refresh in the UI.** The frontend makes a new random user ID on every load, so it starts with an empty list (the old data is still in storage under the old ID).
- **Updating by chat is unreliable.** The prompt shows the model task numbers but not task IDs, while `update` and `delete` need the ID.

See [docs/LIMITATIONS.md](docs/LIMITATIONS.md) for the full list and suggested fixes.

## Documentation

| Doc                                          | Read it for                                                  |
| -------------------------------------------- | ------------------------------------------------------------ |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Components, request flow, prompt design, storage model       |
| [docs/API.md](docs/API.md)                   | Every endpoint with example requests and responses           |
| [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)   | Local setup, configuration, deploying, debugging             |
| [docs/LIMITATIONS.md](docs/LIMITATIONS.md)   | Known issues and ideas for improvement                       |
| [CONTRIBUTING.md](CONTRIBUTING.md)           | How to propose changes                                       |

## Built with

- [Cloudflare Workers](https://developers.cloudflare.com/workers/) for the HTTP API
- [Durable Objects](https://developers.cloudflare.com/durable-objects/) (SQLite-backed) for per-user state
- [Workers AI](https://developers.cloudflare.com/workers-ai/) running `@cf/meta/llama-3.3-70b-instruct-fp8-fast`
- [Cloudflare Pages](https://developers.cloudflare.com/pages/) for the static frontend
- [Wrangler](https://developers.cloudflare.com/workers/wrangler/) for local dev and deploys

## Author

**Dev Patel** · [GitHub](https://github.com/devpatel122003) · [LinkedIn](https://linkedin.com/in/devpatel122003)

## License

[MIT](LICENSE)
