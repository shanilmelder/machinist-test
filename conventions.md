# Conventions

- No CLAUDE.md / AGENTS.md in the repo yet (2026-12-14).
- No dependencies, no build step, no framework. ES modules (`"type": "module"`).
- Use `node:` prefixed built-ins. Tests use `node:test` + `node:assert/strict`, in `test/*.test.js`.
- Accessibility matters: status region with aria-live, visible :focus-visible, `.visually-hidden` utility.
- Server tests start `createServer(root)` on port 0 and `await` `server.close` in `t.after`. Traversal tests use raw `node:http` requests (fetch normalises `..`) and a subdirectory root so an outside file really exists; assert exact status codes (403), not just `!= 200`.
