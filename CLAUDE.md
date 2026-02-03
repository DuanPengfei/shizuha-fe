# CLAUDE.md

This file provides guidance for Claude Code when working with this codebase.

## Project Overview

Shizuha is a markdown editor built as an Electron desktop application with React. It features a split-panel interface for editing and preview, supporting multiple view modes, custom fonts, PDF export, and file management from a local directory (`~/shizuha/`).

## Tech Stack

- **React 18** - UI library (class-based components)
- **Redux 4** - State management (manual Redux, not Redux Toolkit)
- **Electron 18** - Desktop application framework
- **Ant Design 4** - UI component library
- **Webpack 5** - Module bundler
- **markdown-it** - Markdown parser with task list support

## Commands

```bash
npm install        # Install dependencies
npm run dev        # Start dev server on port 7819
npm run build      # Build production bundle to dist/
npm run package    # Package as macOS Electron app
```

## Project Structure

```
src/
├── index.js                    # App entry point
├── components/
│   ├── markdown/               # Main markdown editor feature
│   │   ├── index.js            # Main component with file loading
│   │   ├── editor.js           # Text editor with keyboard shortcuts
│   │   ├── render.js           # Markdown preview renderer
│   │   ├── header.js           # Toolbar with view mode, font controls
│   │   └── printer.js          # PDF export functionality
│   └── nav/                    # Navigation bar and routing
│       └── index.js
└── redux/
    ├── index.js                # Store configuration
    ├── markdown.js             # Markdown content & settings reducer
    └── file.js                 # Local file state reducer
electron/
└── main.js                     # Electron main process (IPC handlers)
```

## Code Conventions

- **Class Components**: All React components use class-based syntax (no hooks)
- **Redux Connect**: Components use `connect()` HOC pattern
- **Private Methods**: Prefixed with underscore (e.g., `_markdownToHTML`)
- **Naming**: PascalCase for components, camelCase for functions
- **View Modes**: Binary string representation ("00", "01", "10", "11")
  - First digit: show file tree (0=no, 1=yes)
  - Second digit: show editor (0=no, 1=yes)

## Key Files

- `src/components/markdown/index.js` - Main markdown editor component
- `src/components/markdown/header.js` - Toolbar with view mode controls
- `src/redux/markdown.js` - Redux reducer for markdown state
- `electron/main.js` - Electron main process with file IPC handlers

## State Management

Redux store with two reducers:
- `markdown` - Content, view mode, font settings
- `localFile` - File list from local directory

State is persisted to localStorage on every update and restored on app startup.

## IPC Communication

Electron IPC channels for file operations:
- `file:list` - Lists files from ~/shizuha/ directory
- `file:content` - Reads file content by path

## No Testing or Linting

This project does not have ESLint, Prettier, TypeScript, or testing frameworks configured.
