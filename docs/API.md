# API Reference

Base URL (deployed): `https://ai-task-assistant.devpatel-neu.workers.dev`
Base URL (local): `http://localhost:8787`

## Common behavior

- **User selection.** Send `X-User-Id: <any string>` to choose whose data you read and write. Without it, the user is `demo-user`. There is no authentication.
- **CORS.** Every response includes `Access-Control-Allow-Origin: *`, allows `GET, POST, OPTIONS`, and allows the `Content-Type` and `X-User-Id` headers. `OPTIONS` requests return an empty `200`.
- **Format.** Request and response bodies are JSON.
- **Errors.**
  - `404 {"error": "Not found"}` for unknown paths
  - `405 {"error": "Method not allowed"}` for the wrong method
  - `500 {"error": "<message>"}` for unexpected errors (for example, a body that isn't valid JSON)

---

## `POST /chat`

Send a natural-language message. The assistant may change the task list as a side effect.

**Request**

```json
{ "message": "Add a high priority task to finish the report" }
```

**Response `200`**

```json
{
	"reply": "I've added a high priority task: finish the report.",
	"action": "add",
	"tasks": [
		{
			"id": "1735689600000",
			"title": "Finish the report",
			"description": "",
			"priority": "high",
			"status": "pending",
			"createdAt": "2025-01-01T00:00:00.000Z"
		}
	]
}
```

| Field    | Type   | Meaning                                                    |
| -------- | ------ | ---------------------------------------------------------- |
| `reply`  | string | Text to show the user                                      |
| `action` | string | `add`, `update`, `delete`, or `none`                       |
| `tasks`  | array  | The user's full task list after the action was applied     |

The `reply` wording comes from the LLM (or from the fallback), so it will vary.

**Example**

```bash
curl -X POST https://ai-task-assistant.devpatel-neu.workers.dev/chat \
  -H "Content-Type: application/json" \
  -H "X-User-Id: alice" \
  -d '{"message": "What are my tasks?"}'
```

---

## `GET /tasks`

Return the user's task list.

**Response `200`**: an array of task objects (empty array if none).

```bash
curl https://ai-task-assistant.devpatel-neu.workers.dev/tasks -H "X-User-Id: alice"
```

---

## `POST /tasks`

Change tasks directly, without going through the LLM. Useful for scripts, tests, or a future non-chat UI. The response is always the full task list after the change.

### Add

```json
{
	"action": "add",
	"title": "Call the bank",
	"description": "Ask about the card fee",
	"priority": "low",
	"status": "pending"
}
```

Only `title` is expected; `description` defaults to `""`, `priority` to `"medium"`, `status` to `"pending"`.

### Update

```json
{ "action": "update", "id": "1735689600000", "updates": { "status": "completed" } }
```

`updates` is merged into the existing task. Unknown IDs are ignored.

### Delete

```json
{ "action": "delete", "id": "1735689600000" }
```

Unknown IDs are ignored.

**Example**

```bash
curl -X POST https://ai-task-assistant.devpatel-neu.workers.dev/tasks \
  -H "Content-Type: application/json" \
  -H "X-User-Id: alice" \
  -d '{"action": "add", "title": "Call the bank", "priority": "low"}'
```

---

## `GET /history`

Return the user's stored chat history: up to the 50 most recent messages, oldest first.

**Response `200`**

```json
[
	{ "role": "user", "content": "Add a task to buy groceries", "timestamp": 1735689600000 },
	{ "role": "assistant", "content": "Done! I added \"buy groceries\".", "timestamp": 1735689601234 }
]
```

The bundled frontend does not call this endpoint yet.

---

## Task object

| Field         | Type   | Values / notes                                    |
| ------------- | ------ | ------------------------------------------------- |
| `id`          | string | `Date.now()` at creation, e.g. `"1735689600000"`  |
| `title`       | string |                                                   |
| `description` | string | May be empty                                      |
| `priority`    | string | `high`, `medium`, `low`                           |
| `status`      | string | `pending`, `completed`                            |
| `createdAt`   | string | ISO 8601 timestamp                                |
