# Contributing

Thanks for taking a look. Bug reports, fixes, and small improvements are all welcome.

## Reporting a problem

Open an issue with:

- What you did (the message you typed, or the request you sent)
- What you expected and what happened instead
- Any errors from the browser console or `npx wrangler tail`

Check [docs/LIMITATIONS.md](docs/LIMITATIONS.md) first; your issue may already be listed there with a suggested fix.

## Making a change

1. Fork the repo and create a branch from `main`.
2. Set up and run locally by following [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).
3. Keep changes focused. Format with `npx prettier --write src public`.
4. Test by hand against `wrangler dev` (there is no automated suite yet; adding one is a welcome contribution).
5. Update the docs if you change an endpoint, a stored field, or a setup step.
6. Open a pull request describing what changed and how you tested it.

By contributing, you agree your work is released under the [MIT License](LICENSE).
