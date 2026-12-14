# Project: habit-tracker (shanilmelder/machinist-test)

No-build, no-framework browser habit tracker. Plain HTML/CSS/ES modules, data in localStorage only. Node >= 22 only for the dev server and tests; no npm dependencies.

Layout (created in issue #13, 2026-12-14):
- `index.html`, `styles.css` at repo root; `src/app.js` is the entry module (only finds `#habits` so far).
- `index.html` has `<main>` > `h1`, `section#habits` (aria-labelledby `habits-heading`), and `p#status` (role=status, aria-live=polite, `.visually-hidden`).
- `scripts/serve.js`: zero-dep static server, exports `createServer(rootDir)`; listens only when run directly, on 127.0.0.1, PORT default 8000, serving the repo root (parent of scripts/, not cwd).
  - Traversal / symlink escape / sibling-prefix -> 403; malformed %-encoding -> 400; any path segment starting with `.` -> 404 (keeps .git private); missing -> 404.
  - Content types carry `charset=utf-8`; JS is `text/javascript`.
- `test/smoke.test.js`: `node:test` tests (6): index.html structure, package.json script, server status/content types, traversal, dotfiles.
- `.github/workflows/ci.yml`: Node 22, `npm test`, on pull_request and push to main.

Commands:
- Run: `npm start` then open http://localhost:8000 (file:// breaks ES modules).
- Test: `npm test` (`node --test`). No lint or build step. `orch` check = `npm test`.
