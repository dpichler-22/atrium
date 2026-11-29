# Changelog

All notable changes to Atrium are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Italian interface. Atrium follows the browser's language and falls back to English.
- Click the <kbd>/</kbd> in the search bar to see the commands. New users get a one-time tip about it.

### Fixed

- Link icons no longer show Google's grey globe for deep pages and subdomains (like `mail.proton.me/u/1/inbox`). Atrium now tries the page, then the site, then the main domain, before falling back to a letter.

## [1.3.0] - 2026-10-19

The first public release.

### Features

- Large clock and date, three world times and EUR exchange rates.
- One search bar with Google suggestions, open tabs, your links and your history.
- Slash commands: `/claude`, `/gpt`, `/gemini`, `/yt`, `/x`, `/in`, `/drive`, `/img`, `/meetnow`, `/tab`, `/history` and `/ports`.
- Links in tabs and folders, with inline editing and live drag and drop.
- Google account switcher for Google links.
- Dark theme by default, with a light mode.
- English interface. Dates and suggestions follow your browser's language.

[1.3.0]: https://github.com/dpichler-22/atrium/releases/tag/v1.3.0
