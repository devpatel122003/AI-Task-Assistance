# Architecture

This document explains how the pieces of AI Task Assistant fit together and why they are split the way they are. For endpoint details see [API.md](API.md).

## Components

| Component        | File                   | Runs on            | Job                                                                 |
| ---------------- | ---------------------- | ------------------ | ------------------------------------------------------------------- |
| Frontend         | `public/index.html`    | Cloudflare Pages   | Chat box and task list; calls the Worker with `fetch`               |
| Worker           | `src/index.js`         | Cloudflare Workers | Handles CORS, reads the user ID, forwards to the right Durable Object |
| `TaskManager`    | `src/task-manager.js`  | Durable Object     | Owns one user's tasks and chat history; calls the LLM               |
| LLM              | (binding `AI`)         | Workers AI         | `@cf/meta/llama-3.3-70b-instruct-fp8-fast` turns text into actions  |

Bindings are declared in `wrangler.toml`:

- `AI` gives the code access to Workers AI.
- `TASK_MANAGER` is the Durable Object namespace for the `TaskManager` class.
- The `v1` migration registers `TaskManager` as a SQLite-backed Durable Object class (`new_sqlite_classes`).

## Why a Durable Object per user

A Durable Object is a single instance with its own storage that Cloudflare guarantees only one copy of runs at a time. The Worker does:

```js
const id = env.TASK_MANAGER.idFromName(userId);
const stub = env.TASK_MANAGER.get(id);
return stub.fetch(request);
```

`idFromName` always gives the same object for the same name, so all of one user's requests land on one object. That gives:

- **Isolation.** One user's tasks never sit in the same storage as another's.
- **No lost updates.** Requests to one object are handled one at a time, so two chat messages sent quickly can't both read the old task list and overwrite each other.
- **No database to run.** State lives in the object's built-in storage.

## Request lifecycle: `POST /chat`

```mermaid
sequenceDiagram
    participant B as Browser
    participant W as Worker
    participant D as TaskManager (DO)
    participant AI as Workers AI

    B->>W: POST /chat {message} + X-User-Id
    W->>D: forward request (idFromName(userId))
    D->>D: load chatHistory and tasks, append user message
    D->>AI: system prompt (with task list) + last 10 messages
    AI-->>D: text (should be JSON)
    alt valid JSON
        D->>D: parse {reply, action, taskData}
    else unparseable
        D->>D: keyword fallback builds {reply, action, taskData}
    end
    D->>D: apply action, save history (max 50), read tasks
    D-->>W: {reply, action, tasks}
    W-->>B: same body + CORS headers
```

Step by step, in `handleChat`:

1. **Load state.** Reads `chatHistory` and `tasks` from storage and appends the new user message to the history.
2. **Build the prompt.** The system prompt lists current tasks as `1. [status] title (priority priority)` and spells out three JSON reply shapes (add, query, update) plus rules: JSON only, priority must be `high`, `medium`, or `low`, default `medium`.
3. **Call the model** with the system prompt and the last 10 history entries, `temperature: 0.5`, `max_tokens: 512`.
4. **Extract text.** Workers AI responses can come back in a few shapes, so the code checks `response`, `result.response`, and `text` in turn.
5. **Parse.** Strips Markdown code fences, takes the first `{ ... }` block with a regex, and runs `JSON.parse`. Missing `reply` or `action` fields get safe defaults.
6. **Apply.** If `action` is not `none` and `taskData` is present, `executeTaskAction` adds, updates, or deletes the task.
7. **Persist.** Appends the assistant reply to history, trims history to the last 50 entries, and saves it.
8. **Respond** with the reply, the action taken, and the full updated task list.

## Two layers of fallback

The model doesn't always follow formatting instructions, and the AI call can fail outright. The code handles both:

| Failure                                  | Where it's caught              | What happens                                                                                                   |
| ---------------------------------------- | ------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| Model replies but output isn't valid JSON | inner `try` around parsing      | Keyword matching on the user message: `add`/`create` → add task, `complete`/`done`/`finish` → complete the first task, `what`/`show`/`list` → list tasks, else a help message. The result then goes through the normal apply-and-save path. |
| `AI.run` throws (network, quota, binding) | outer `try` around the whole call | Smaller keyword fallback that only handles add and list. History is **not** saved on this path.                 |

For "add", the fallback takes the task title by deleting leading phrases such as "add a task to" or "create", and picks priority by looking for the words "high" or "low" anywhere in the message.

## Data model

Each Durable Object stores two keys:

**`tasks`**: an array of

```json
{
	"id": "1735689600000",
	"title": "Buy groceries",
	"description": "",
	"priority": "high | medium | low",
	"status": "pending | completed",
	"createdAt": "2025-01-01T00:00:00.000Z"
}
```

`id` is `Date.now()` as a string at creation time.

**`chatHistory`**: an array of up to 50 entries:

```json
{ "role": "user | assistant", "content": "text", "timestamp": 1735689600000 }
```

## Frontend

`public/index.html` is one self-contained file with inline CSS and JavaScript:

- On load it creates a random user ID (`user-xxxxxxxxx`) and calls `GET /tasks`.
- `sendMessage()` posts to `/chat`, disables the input while waiting, shows the reply, and re-renders the task list from the `tasks` field of the response.
- Task cards are colored by priority (red high, orange medium, green low); completed tasks are faded and struck through.
- User-supplied text is inserted with `textContent` or passed through `escapeHtml()` to avoid HTML injection.
- Below 968px wide, the two panels stack vertically.

The Worker URL is hard-coded in the `API_URL` constant.

## Design trade-offs

- **JSON-in-text instead of tool calling.** Simple to implement with any chat model, but depends on the model following instructions, which is why the fallback exists.
- **Whole-array storage.** Tasks are stored as one array and rewritten on every change. That keeps the code short and is fine for a personal list, but it doesn't scale to thousands of tasks.
- **Client-chosen user ID.** Keeps the demo login-free at the cost of any real access control. See [LIMITATIONS.md](LIMITATIONS.md).
