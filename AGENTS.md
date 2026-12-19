# AGENTS.md

Instructions for coding agents working in this repository. `CLAUDE.md` imports this file, so change the rules here and nowhere else.

## Project

`app` is a placeholder name. The product and the tech stack are not decided yet. Do not assume a language, framework, or package manager until this section names one.

This repository is public. Everything committed here, and everything written in issues and pull requests, is visible to anyone.

## Language

Write everything that lands in the repository or on GitHub in English: commit messages, pull request titles and bodies, issues, code comments, and documentation.

## Workflow

Every change follows the same path:

1. Start from a GitHub issue that describes the change. Create one if none exists.
2. Create a branch from the latest `main`.
3. Commit on that branch and push it to `origin`. Work in this repository, not in a fork.
4. Open a pull request into `main`. Put `Closes #<issue number>` in the body so the issue closes when the pull request merges.
5. The other team member reviews and approves the pull request.
6. Squash merge. GitHub deletes the branch after the merge.

Do not push directly to `main`.

Until the project starts, repository setup changes go directly to `main`. Remove this paragraph when the `main` ruleset is turned on.

## Branches and commits

Name a branch `<type>/<issue number>-<short-description>`, for example `feat/12-login-screen`.

Write pull request titles as Conventional Commits: `<type>: <summary>`, for example `feat: add login screen`. A squash merge turns the pull request title into the commit on `main`, so the title is what ends up in the history. Use the same format for commit messages on the branch.

Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`.

## Pull requests

Fill in every section of `.github/pull_request_template.md`. Under "Test Results", say what you ran and what happened. If you could not test something, say so.

## Secrets

Never commit secrets: API keys, tokens, passwords, or `.env` files. `.gitignore` excludes `.env` files. To document which variables are needed, commit a `.env.example` with placeholder values.

If a secret is committed by mistake, stop and tell the team. Deleting it in a later commit does not remove it from the history, so the key has to be revoked.

## Agent skills

### Issue tracker

Issues and specs live in this repository's GitHub Issues, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels, each named after its role. Four of them are not created on GitHub yet. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` at the repository root and ADRs in `docs/adr/`, each created when first needed. See `docs/agents/domain.md`.
