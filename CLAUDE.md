# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is **Noctalia Lilac AMOLED for Firefox** — a userChrome theme applying the Noctalia Lilac AMOLED color palette to Mozilla Firefox. Forked from the Rosé Pine for Firefox theme structure.

There is no build system, package manager, or compilation step. The project consists entirely of CSS and SVG files that users copy directly into their Firefox profile's `chrome/` directory.

## Palette (source of truth: `~/nixos/home/lia/quickshell.nix`)

| Name         | Hex       | CSS Usage                        |
|--------------|-----------|----------------------------------|
| base         | `#000000` | Main background (AMOLED black)   |
| surface      | `#110d1a` | Selected tab bg, secondary bg    |
| overlay      | `#4c3a70` | Borders, muted elements          |
| subtle       | `#c79aff` | Tab text, icons, highlights      |
| text         | `#e8d8ff` | Panel text, wordmarks            |
| love         | `#ff6f9b` | Active tab indicator             |
| gold         | `#d8b4ff` | Sidebar, URL results             |
| rose         | `#e0c1ff` | Private browsing accents         |
| pine         | `#a8e6cf` | URL bar text, URL links          |
| iris         | `#b58fff` | Sound-playing tab, light accents |

## Repository Structure

All distributable files live in `dist/`:

- **userChrome.css** — Styles Firefox's UI chrome (toolbar, tabs, navbar, navigation buttons). Hardcodes palette hex values in CSS custom properties. Sets custom fonts (FiraCode Nerd Font for tabs, Fira Code for URL bar), 32px tab height, centered URL text, hidden tracking/identity icons, and custom SVG nav buttons.
- **userColors.css** — Defines color variables consumed by `userContent.css`. Organizes colors into dark/word/light/other groups, then maps them to semantic `--base_color`/`--outer_color`/`--orbit_color` aliases via `@media` blocks for light theme, dark theme, and private browsing.
- **userContent.css** — Imports `userColors.css` and styles Firefox internal pages (`about:newtab`, `about:home`, `about:blank`, `about:config`, reader view). Applies light/dark variants via `[lwt-newtab-brighttext]` selectors.
- **SVG icons** (`add.svg`, `left-arrow.svg`, `right-arrow.svg`) — White toolbar icons with drop-shadow filters.

## Color Architecture

Two separate systems coexist:

1. **userChrome.css** uses hardcoded hex values in `--mff-*` and `--uc-*` custom properties directly in `:root`. These are not derived from `userColors.css`.
2. **userColors.css + userContent.css** use a layered variable system: raw color groups (`--dark_color*`, `--light_color*`, `--word_color*`, `--other_color*`) are mapped to semantic aliases (`--base_color*`, `--outer_color*`, `--orbit_color`) depending on the active Firefox theme mode.

When changing palette colors, update both `userChrome.css` (hardcoded values) and `userColors.css` (variable definitions).
