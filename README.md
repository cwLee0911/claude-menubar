# claude-menubar

An unofficial macOS menu bar app that shows Claude Code usage live.

[![Download for macOS](https://img.shields.io/badge/Download%20for%20macOS-DMG-FF3B5E?style=for-the-badge&logo=apple&labelColor=101214&logoColor=FF3B5E)](https://cwlee0911.github.io/claude-menubar/)

[![claude-menubar website](docs/preview.png)](https://cwlee0911.github.io/claude-menubar/)

## Features

- Shows the current session (5 hours) and weekly (7 days) usage, with reset times
- Stays correct when Claude Code is open in several terminals at once
- Runs in the menu bar without a Dock icon
- Needs no API key and makes no network calls, everything stays on the Mac

## Install

1. Download the DMG from the [website](https://cwlee0911.github.io/claude-menubar/) or [Releases](https://github.com/cwLee0911/claude-menubar/releases/latest). It is signed and notarized, for macOS 14 or later.
2. Install `jq`, which the app uses to read usage data: `brew install jq`
3. Open the app, then use Claude Code as usual.

The app registers itself as the status line command in `~/.claude/settings.json`. If the menu bar shows `--%`, check that `jq` is installed.

## Built with

Swift, AppKit, SwiftUI, Bash. Designed and developed by [Chaewon Lee](https://github.com/cwLee0911).

This repository holds the product page and the download. The source code is private. This project is not affiliated with Anthropic.
