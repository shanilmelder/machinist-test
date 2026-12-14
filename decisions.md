# Decisions

- 2026-12-14: Project is a no-build vanilla JS app served by a zero-dep Node static server; CI runs only `npm test` on Node 22 (issue #13).
- 2026-12-14: Dev server binds 127.0.0.1, 404s dotfile paths, and checks containment on realpaths (symlinks) — from review of #13. Not done: allowlist of served paths (spec says serve the repo root), PORT validation.
