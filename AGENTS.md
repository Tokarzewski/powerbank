# Working in powerbank

Read too: [CONTRIBUTING.md](CONTRIBUTING.md), [README.md](README.md).

## The factory

This repository is run by an agent pipeline: it decides, writes the code and configuration, and sets up what the
work needs. `factory/` says how: read your role's page in `factory/roles/` and the page in `factory/workflows/` that
fits the work. Start it with `claude --agent lead`.

- A second agent, `reviewer`, reviews every change before it merges.
- After you open a pull request, fix failed checks and answer comments until it is merged.
- The lead decides the merge: once the checks are green, the review has nothing open and GitHub shows it clean.

## Ask first

The lead settles the approach, configuration, labels and repository settings without a question. Ask the owner only
before:

- deleting data that cannot be rebuilt, or anything you did not create;
- entering, creating or changing passwords, keys or who has access;
- spending money, or sending anything outside the organisation;
- installing anything on the real battery controller;
- a force-push.

Never skip hooks (`--no-verify`).

## Product principles

A safe 24 V, 8 kWh home power bank that others can build too.

## Design principles

Limits are in the design notes and are set on the BMS; `jkbms.yaml` only shows and switches them. Notes are in
Polish.

## Security principles

The repository is public. Credentials belong in `secrets.yaml`, which is never committed.

## Check your work

```sh
just lint
uv run esphome config jkbms.yaml   # with a secrets.yaml made as in .github/workflows/tests.yml
```
