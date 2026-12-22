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

## License

MIT
