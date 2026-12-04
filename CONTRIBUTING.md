# Contributing to PokeIQ Docs

This repository uses a lightweight GitFlow. The application and docs have independent branches and release schedules.

| Branch | Starts from | Pull request target |
| --- | --- | --- |
| `main` | Initial baseline | Stable, published documentation |
| `develop` | `main` at initialization | Integration branch for reviewed docs changes |
| `docs/<topic>` or `feature/<topic>` | `develop` | `develop` |
| `fix/<topic>` or `chore/<topic>` | `develop` | `develop` |
| `release/<version>` (optional) | `develop` | `main`, then merge `main` back into `develop` |
| `hotfix/<topic>` (urgent corrections only) | `main` | `main`, then merge `main` back into `develop` |

Use short, lowercase, hyphen-separated names, such as `docs/local-development` or `fix/quiz-example`. Create short-lived branches as needed and delete them after merging. For ordinary publishing, open a pull request from `develop` into `main` and use a merge commit to preserve their shared history. Use a merge commit for any merge-back too. Skip a release branch unless you need to freeze a set of docs for review. Do not force-push `main` or `develop`. Tag a coordinated docs release only when it helps readers identify the corresponding application version.

In a pull request, link the relevant application PR, commit, or release when there is one. Mark planned behavior clearly and keep it separate from instructions for the released app. Check links and verify commands or examples against the code version they describe. Keep application setup commands canonical in the app repo; link instead of maintaining two copies. Never include real credentials, personal data, or private deployment details.
