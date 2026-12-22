# Known Limitations and Ideas

This project was built as a short assignment, so it favors a small, readable codebase over production hardening. The issues below come from reading the current code. Each has a suggested fix.

## Security

| Issue | Detail | Suggested fix |
| ----- | ------ | ------------- |
| No authentication | The user is whatever the client puts in `X-User-Id`. Anyone who guesses or reuses an ID can read and change that user's tasks. Requests without the header all share `demo-user`. | Add real auth (for example Cloudflare Access or a signed session token) and derive the Durable Object name from the verified identity. |
| Open CORS | `Access-Control-Allow-Origin: *` lets any website call the API. | Restrict to the Pages domain. |
| No input limits | Message length and task fields aren't validated. | Cap message size and validate `priority` and `status` values before saving. |

## Behavior

| Issue | Detail | Suggested fix |
| ----- | ------ | ------------- |
| Tasks vanish on refresh | `index.html` creates a new random user ID on every page load, so the UI starts empty each time. | Save the ID in `localStorage` and reuse it. |
| Chat updates often miss | The system prompt shows tasks by number and title, but `update` and `delete` need the task `id`, which the model never sees. | Include each task's `id` in the prompt, or let the model refer to the list number and map it to the ID on the server. |
| Fallback "complete" picks the wrong task | The keyword fallback always marks `tasks[0]` complete, even if it's already done or the user meant another task. | Match the task by title words, or pick the first `pending` task. |
| Fallback priority guess is loose | Any message containing "high" or "low" (e.g. "follow up on the highway permit") sets that priority. | Match whole phrases like "high priority". |
| Delete by chat isn't described | The prompt mentions a `delete` action but gives no example shape, so the model rarely produces it. | Add an explicit delete example to the prompt. |
| History lost on AI outage | When `AI.run` throws, the outer fallback replies but doesn't save the exchange to `chatHistory`. | Save history on that path too. |
| Chat history isn't shown after reload | `GET /history` exists but the UI doesn't call it. | Load and render history on page load. |

## Data and scale

| Issue | Detail | Suggested fix |
| ----- | ------ | ------------- |
| Possible ID collisions | Task IDs are `Date.now()`, so two tasks created in the same millisecond share an ID. | Use `crypto.randomUUID()`. |
| Whole-list rewrites | The task list is one stored array, rewritten on every change. | Store tasks individually or use the Durable Object's SQL storage. |
| Prompt grows with the list | Every task is listed in the system prompt. Very long lists use up the context window. | Send only pending or recent tasks. |

## Developer experience

| Issue | Detail | Suggested fix |
| ----- | ------ | ------------- |
| Hard-coded API URL | `API_URL` in `index.html` must be edited by hand per environment. | Serve the frontend from the same Worker (static assets) and use relative URLs. |
| No tests | Nothing checks the parsing or fallback logic automatically. | Add `vitest` with `@cloudflare/vitest-pool-workers`, mock `env.AI`, and test parsing, each fallback branch, and the `/tasks` actions. |
| No CI | Nothing runs on push. | A GitHub Actions workflow running Prettier and tests. |

## Possible features

- Due dates and reminders (Durable Object alarms could trigger them)
- Editing and deleting tasks from the UI directly via `POST /tasks`
- Using Workers AI function calling instead of JSON-in-text prompting
- Streaming replies to the chat panel
