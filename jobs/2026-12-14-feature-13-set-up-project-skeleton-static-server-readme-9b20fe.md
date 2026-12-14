# Set up project skeleton, static server, README and CI (#13)

Branch: feature/13-set-up-project-skeleton-static-server-readme-9b20fe
Outcome: done — small mode, three reviewers, one fix round, re-review accepted; `npm test` 6/6 passes.
Learned: reviewers flagged dotfile (.git) exposure, 0.0.0.0 bind and symlink escape in the static server even though the spec did not ask; worth putting in future server specs up front. CI workflow itself was never run locally.
