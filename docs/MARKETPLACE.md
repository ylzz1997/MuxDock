# Marketplace listing

## Identity

- **Display name:** MuxDock
- **Extension ID:** `muxdock.muxdock`
- **Version:** `0.0.18`
- **Publisher / Open VSX namespace:** `muxdock`
- **Category:** Other
- **License:** MIT
- **Repository:** https://github.com/ylzz1997/MuxDock
- **Issues:** https://github.com/ylzz1997/MuxDock/issues
- **Icon:** `media/icon.png` — 512 × 512 PNG
- **Banner:** `#102335`, dark theme

## Short description

Manage persistent tmux, zmx, screen, Zellij, shpool, abduco and a4 sessions in one terminal dock.

## Overview

Persistent terminal sessions. One dock.

MuxDock puts your terminal on the left and your managers and named sessions on the right. Attach to existing sessions, create new ones, switch between terminal tabs and browse tmux windows without leaving your editor.

![MuxDock in VS Code with three open terminal tabs, a split tmux terminal, and a session tree for tmux and zmx](../media/muxdock-overview.png)

Keep the native behavior of your tools: keyboard shortcuts, pane layouts, status bars, shell prompts and colors. Closing a tab detaches its client while the session continues in the background.

Choose which managers appear, reveal the session filter only when needed and set a maximum number of tabs. Collapse the session panel to give the terminal more space, then restore it with the same toolbar button. Use MuxDock on a local macOS/Linux workspace or on a remote Linux workspace through SSH, WSL or Dev Containers.

## Search keywords

terminal, tmux, zmx, screen, zellij, shpool, abduco, sessions, persistent, multiplexer

## Assets and repository links

The manifest uses the PNG icon. The editable icon source is `media/icon.svg`; the dock's theme-aware monochrome icon remains `media/muxdock.svg`.

The VSIX supplies the root [README](../README.md) to Visual Studio Marketplace and Open VSX. During packaging, `vsce` rewrites the screenshot’s relative path to an HTTPS URL in the public GitHub repository.
