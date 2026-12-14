# Changelog

## Unreleased

- Add `sidebery/onyxfox-menu.sidebery.json`: an optional, separate Sidebery import (Menu section only) that adds "Close tabs above", "Close tabs below" and "Close other tabs" to the tab right-click menu. Built from Sidebery's own default tab menu, so nothing else in it changes. Sidebery already ships these actions; its default menu just omits them. The README (step 6) also documents the keep-my-menu path through the Menu editor.

- Fix the collapsed 44px rail on Sidebery 5.7.0: favicons were pinned to the left of each tab (about 10px off-center), the nav button was off-center with a blue accent ring, and the active tab was an uneven wide box. Nav button, pinned tabs and tabs are now one centered column of 34px-wide tiles, with a soft active tile and no blue ring. Expanded (hover) view is unchanged apart from the softer nav ring.
- Drop the idle `opacity: 0` nav-bar hack and the dead `.lvl-wrapper` selector (no longer in Sidebery 5.7.0).

## 0.1.0 - 2026-06-13

Initial release.

- AMOLED auto-hiding favicon-rail vertical tabs for Firefox + Sidebery.
- `user.js` automates the about:config prefs (`toolkit.legacyUserProfileCustomizations.stylesheets`, `sidebar.revamp = false`).
- `userChrome.css`: hidden native tab bar, 44px-to-260px auto-hide overlay sidebar.
- Sidebery Style Editor CSS: pure-black theme plus collapse-to-favicons, rebuilt for Sidebery v5.5.2 selectors.
- One-click, non-destructive Sidebery styles import (`sidebery/onyxfox.sidebery.json`).
- Install and uninstall scripts for macOS and Linux (bash) and Windows (PowerShell), with backups and `--dry-run`.

Tested on macOS, Firefox 151, Sidebery 5.5.2. Windows and Linux installers are community-tested.
