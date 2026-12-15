# Notes

## What's in CLAUDE.md and what I left out

`CLAUDE.md` has a one-line description, the commands I run most (`npm run dev`, `npm test`, `npm run lint`, plus how to run a single test file or a single test by name), conventions taken from the existing code, and a short architecture section. The conventions are rules Claude could get wrong without being told: use CommonJS `require` rather than `import` (the lint config would reject `import`), write tests with `node:test` + `supertest` rather than Jest, keep data access in `db/store.js` rather than in routes, and return errors as `{ error: "..." }`. The architecture section explains things that take reading several files to see: why `server.js` only calls `listen()` when run directly (so tests can import `app`), how to add a new resource, and that the in-memory store is shared across tests in one run.

I left out the course setup steps from the README, a file-by-file listing (Claude can list the files itself), generic advice like "write clean code", and anything from `.env`. Keeping the file short means every line gets loaded into every session without burying the rules that matter.

## Permission rules

- **Allow:** `npm test`, `npm run lint`, `node --test`, and read-only git commands (`status`, `diff`, `log`). These are safe and run constantly, so approving them each time is just friction.
- **Ask:** `git push` and `npm install`. Pushing publishes work and installing pulls third-party code, so I want to confirm each time.
- **Deny:** reading or editing `.env` (including `cat .env`), force-push (`--force` / `-f`), and `git reset --hard`.

Without the deny rules, Claude could read `.env` while debugging config and copy real secrets into the conversation, a commit or a log. A force-push could overwrite teammates' commits on the remote, and `git reset --hard` would throw away uncommitted work. Neither can easily be undone. `.env.example` stays readable on purpose, because it documents which variables exist without holding real values.

## Verification

<!-- TODO: fill in after checking in a fresh `claude` session -->
- `/memory`: CLAUDE.md shows as loaded — _confirm_
- `/permissions`: allow / ask / deny rules appear — _confirm_
- Asked "How do I run the tests here?" and Claude answered from CLAUDE.md — _confirm_
