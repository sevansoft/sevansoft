# AGENTS.md

Guidance for AI coding agents and humans working in this repository. `CLAUDE.md` is a symlink to this file. Keep
this file tool-agnostic and edit only this file.

The `sevansoft/sevansoft` profile repository. GitHub shows its `README.md` at the top of the public profile page
for `sevansoft`. There is no code, build, test or deployment. This repository is **public**.

## Layout

- `README.md`: the profile text. It shows a GitHub stats card (an image from `github-stats-extended.vercel.app`)
  and keeps GitHub's starter suggestions inside an HTML comment, which does not render.

## Rules

- Only add facts the owner gives you, and no personal contact details unless asked.
- External images must be served over HTTPS and take no tokens in their URLs.

## Readability

- Make code explain itself: choose function, variable and type names that say what a thing does and why it exists, so a reader understands the intent without a comment.
- When a block needs explaining, prefer renaming it or extracting a well-named function over adding a comment.
- Write a comment only for the "why" a name cannot carry: a workaround, a non-obvious constraint, or a link to a ticket or issue.
- Do not write comments that restate what the code does.

## Workflow

- Check the change in GitHub's rendered preview: it is exactly what the profile page shows.
- Open pull requests against `main` and assign them to `@sevansoft`.
