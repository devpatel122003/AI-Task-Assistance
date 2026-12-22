# AI task assistant

Cloudflare Worker for task lists and chat with per-user Durable Object storage and Workers AI.

[The Worker](src/index.js) chooses a TaskManager by X-User-Id. [TaskManager](src/task-manager.js) handles `/tasks`, `/chat` and `/history`. Requests without the header share the demo-user object. Anyone can choose a header value, so keep personal tasks out of this demo.

## Try the storage path

Install Node.js and npm. Run `npm ci` and `npm run dev`. Use the local origin printed by Wrangler if it differs from this example.

```sh
curl -H 'X-User-Id: example' http://localhost:8787/tasks
```

Repeat with a different ID to inspect a separate list. A POST to `/chat` takes JSON such as `{"message":"List my tasks"}`. Chat can use a remote AI binding and consume quota.

[wrangler.toml](wrangler.toml) defines AI and TASK_MANAGER. Check the Cloudflare account, bindings and migrations before using `npm run deploy` to publish the Worker. Review the API destination in [the browser client](public/) separately.

## Create a task without calling the model

With Wrangler running, send both requests to the same Durable Object. The first request writes a task. The second reads the stored list.

```sh
curl -sS http://localhost:8787/tasks \
  -H 'Content-Type: application/json' -H 'X-User-Id: walkthrough' \
  -d '{"action":"add","title":"Review the release notes"}'
curl -sS -H 'X-User-Id: walkthrough' http://localhost:8787/tasks
```

Find the title in the returned array. The handler generates an ID and defaults to medium priority and pending status. Repeating the POST adds another task.

| Request | Behavior |
| --- | --- |
| POST /tasks with action `update` | Supply the task ID as `id` and changed fields in `updates`. |
| POST /tasks with action `delete` | Supply the ID of a disposable task. Check the returned array for its removal. |
| GET /history | Read the chat history for this identity. |

The [browser UI](public/index.html) and direct API clients share the same identity convention. When the interface appears empty, compare its header and API origin with the terminal request. Chat history and tasks occupy separate storage keys, so adding a task directly does not create a chat turn.

## License

MIT
