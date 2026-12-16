# Contributing to powerbank

How changes land in this repository. What the project is and how to set up the local secrets are
in [README.md](README.md); the design notes are in
[DIY-Home-Powerbank-24V-8kWh-v4.md](DIY-Home-Powerbank-24V-8kWh-v4.md).

## Language

The design and research notes are in Polish; keep them in Polish. The README, this file, commit
messages and pull requests are in English (UK spelling).

## Branches and commit messages

- Work on a branch and open a pull request; do not push to `main`. Branch names are
  `<type>/<description>`, for example `chore/untrack-secrets`,
  `chore/deps-security-2026-10-22` or `docs/contributing-close-out`. Dependabot opens its own
  `dependabot/uv/<package>-<version>` branches.
- Commit subject: a short imperative sentence, for example `Stop tracking the local secrets file;
  add an example` or `Bump esphome to 2026.10.0 and starlette to 1.3.1 to clear Dependabot
  alerts`.

## Tooling

- Python dependencies are managed with uv (`uv.lock`): `uv sync`, `uv run esphome ...`. Do not
  use bare `pip`.
- `just --list` shows the recipes: `just lint` (ruff), `just check` (pytest), `just update`.

## Secrets

`jkbms.yaml` reads its Wi-Fi, API and OTA credentials from `secrets.yaml`, which is git-ignored.
Never commit `secrets.yaml`, `.esphome/` or any real key or password; change
`secrets.yaml.example` only with placeholder values.

## Closing a session

Before you end a session that changed this repository, whether you are a person or an agent:

1. List every rule, decision or convention the owner gave during the session that is not yet
   written down in this file or in the README. Examples: naming, paths, release steps, tools to
   avoid.
2. Write each one down in the same change, or open an issue if it needs discussion. A rule that
   exists only in the chat is lost at the next context limit.
3. If work is left half done, put a short dated hand-over note in the pull request description:
   what landed, what ran and what did not, what is still open, and ONE next action.
4. In your final report, say which rules you recorded and where, and which you did not.
