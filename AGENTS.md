# AggioLabs.com

Instructions for any AI model or coding agent working in this repository (Claude
Code, Codex, Cursor, Copilot, Gemini...).

This repository is the main website of Aggio Labs, <https://aggiolabs.com>: it
says what Aggio Labs is and links to its applications. Its pages are written by
hand in HTML and CSS, in French and in English, and served as they are.

## Read the conventions first

- [Conventions/README.md](Conventions/README.md): the rules of this repository,
  then the file of each topic it lists before changing what it covers.
- The conventions of Aggio Labs, in
  <https://github.com/Aggio-Labs/.github/tree/main/conventions>: Git, Files,
  Markdown, Credits, GitHub Actions, and those of the languages used here (HTML,
  CSS).

## Checks to run

```sh
npx markdownlint-cli2@latest "**/*.md"
npx html-validate@latest -c .github/linters/.htmlvalidate.json \
    --ext htm,html Site
stylelint --config .github/linters/.stylelintrc.json \
    --config-basedir "$(npm root -g)" "**/*.css"
actionlint
```

## The conventions of this repository

@Conventions/README.md
