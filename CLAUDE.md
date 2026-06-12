# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal collection of tattoo sleeve ideas. Not a code project — there is no build system, no tests, no package manifest. Contents:

- `todd-tattoo-sleeve-ideas.md` — the canonical list of tattoo subjects under consideration.
- Image files (`.png`, `.jpg`) at the repo root — reference images, one per subject, named after the subject (e.g. `blue-bird.jpg`, `romanesco-broccoli.png`).

## Working conventions

- When adding a new idea, append it to the list in `todd-tattoo-sleeve-ideas.md` and, if a reference image is provided, save it at the repo root using a kebab-case filename that matches the list entry.
- When removing an idea, remove both the list entry and its reference image so the two stay in sync.
- Image filenames are the link between the list and the assets — keep them descriptive and lowercase-kebab-case.
