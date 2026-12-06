# Changelog

This file records changes to the public repository `nyzdlk/prompt-engineering-for-journalism`.
Dates below are taken from git commit timestamps and are written in Europe/Istanbul (UTC+3).
Version strings are copied from folder READMEs already on `main`. No version number and no release date has been invented. There are no GitHub releases and no git tags on this repository as of 6 December 2026.

## 6 December 2026

- Root `README.md`: add folder links for Unified Journalist System and AI System Architecture, matching the existing Seven-Step Framework link. The section text is unchanged.
- `ai-system-architecture/README.md`: correct the trigger typo `HAFTALİK` to `HAFTALIK` (the Turkish word is haftalık).
- This changelog: move the 2 December items out of Unreleased, because those changes were already on `main`.

## 2 December 2026

Commits on `main` (author name in these commits: `nyzdlk`). Timestamps are Europe/Istanbul.

- `09b8a234` (08:07) — Remove the Editorial Rule System section and the link to `editorial-rule-system/README.md` from the root README. The Seven-Step Framework, Unified Journalist System and AI System Architecture sections were left in place.
- `df3eaeb6` (08:09) — `ai-system-architecture/README.md`: stop listing platform files (`main-system.md`, `chatgpt.md`, `claude.md`, `gemini.md`) that are not in the repository. The documented design and the v4.1 version notes are unchanged.
- `23652a38` (08:12) — Fix character encoding in the architecture README (restore UTF-8 characters).
- `ffcc116f` (08:15) — Add this `CHANGELOG.md`, a `CITATION.cff`, and a `.gitignore`.

## 24 November 2026

Commits on `main` (author name in these commits: `nyzdlk`). Timestamps are Europe/Istanbul.

- `071ef857` (06:55) — Remove circumflex letters from Turkish text in `unified-journalist-system/gemini.md`, `grok.md`, `perplexity.md` and `unified.md`.
- `60c7c253` (06:46) — Root `README.md`: replace "eighteen years" with "since 2010"; clarify the measurement note for copy-desk approval time. This commit also removed the `editorial-rule-system/` folder that had been added earlier the same day, while the root README section and link were left in place (the leftover is what the Unreleased README edit removes).
- `e8b070cd` (06:40) — README year wording set to "since 2023" in places that had said "over two years"; other README corrections. (A write-up folder added in this commit was removed in `60c7c253`.)
- `75ab9814` (06:27) — "Update experience to eighteen years" (corrected later the same day in `60c7c253`).
- `988a9432` (06:26) — "Fix name, timing figures, unsupported claims, and outdated sections".

## 25 April 2026

First public commits on this repository (author name in these commits: Niyazi Dölek). All times Europe/Istanbul. Messages are the original commit subjects.

- `20dbbba9` (15:50) — Initial commit (includes `LICENSE`, MIT, Copyright 2026 Niyazi Dölek).
- `3c8b9bbb` (15:51), `41574676` (15:58), `ef38641e` (16:05), `536ec6f7` (16:09) — README files: root, `seven-step-framework/README.md`, `ai-system-architecture/README.md`.
- `cfd36787` (16:11) — Create `unified-journalist-system/unified.md`.
- `0a4237d7` (16:12) — Create `unified-journalist-system/gemini.md`.
- `acd87fe9` (16:13) — Create `unified-journalist-system/grok.md`.
- `0b0d03ba` (16:13) — Create `unified-journalist-system/perplexity.md`.
- `4e8867ca` (16:15) — Create `unified-journalist-system/README.md`.

## Documented component versions (no git tags yet)

These strings are already in folder READMEs on current `main`. The READMEs do not give a date for when each version was cut, so no date is assigned here.

- `unified-journalist-system`: **v9.0** (folder README). That README also records earlier drift (UNIFIED v8.0 + platform v4.0) and says v9.0 unifies the version line.
- `ai-system-architecture`: **v4.1** (folder README). The same file lists earlier versions, without dates: v4.0, v3.0, v2.0.
