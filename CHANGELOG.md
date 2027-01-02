# Changelog

This file lists the changes in each version. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- New README banner that shows the four steps: Plan, Learn, Practise and Recap.

## [1.0.0] - 2027-01-01

First stable version. Nothing changes in the lessons since 0.2.1.

## [0.2.1] - 2027-01-01

### Added

- Lessons on health, legal, insurance, money and safety topics say that they are general knowledge from an AI, not professional advice.
- A private way to report security or privacy problems.

## [0.2.0] - 2027-01-01

### Changed

- `adapt-to-me` changes the teaching for the current conversation only. It no longer saves rules about how you like to learn.
- The learning record is now an optional progress file. It holds course progress only, and Claude opens it only when you ask to continue.
- `mental-map` and `recap` no longer look for drawing or scheduling tools by themselves.

### Added

- Three example prompts and a troubleshooting section in the README.

## [0.1.0] - 2027-01-01

First release.

### Added

- Seven skills: `define-topic`, `plan-lessons`, `teach-lesson`, `mental-map`, `lesson-notes`, `recap` and `adapt-to-me`. Type `/mteach:` before a skill's name, or ask in your own words.
- A learning record and learning rules, which Claude saves only after you agree, in a file or document you can open.
