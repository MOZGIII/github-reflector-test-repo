# github-reflector-test-repo

Workflows that end in known ways, for trying
[github-reflector](https://github.com/MOZGIII/github-reflector) against real GitHub. Each runs
on every push and by hand.

| Workflow           | What a run of it does                                    |
| ------------------ | -------------------------------------------------------- |
| `fails-once.yml`   | Fails on its first attempt, and passes on a re-run.      |
| `always-fails.yml` | Fails on every attempt.                                  |
| `times-out.yml`    | Runs past its one-minute limit.                          |
| `passes.yml`       | Passes.                                                  |

Nothing here is meant to be fixed.

The pull request from `view-test` and the first issue are there to be viewed.
