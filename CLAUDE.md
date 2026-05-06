# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A simple CRUD API built with Node.js and Express 5. The entry point is `index.js`.

## Commands

```bash
# Install dependencies
npm install

# Start the server
node index.js

# (No test runner configured yet — package.json test script is a placeholder)
```

## Architecture

- **Runtime**: Node.js with Express 5 (`express@^5.2.1`)
- **Entry point**: `index.js` (referenced in `package.json` `main` field)
- **Pattern**: Single-file or route-module structure depending on how routes are organized as the project grows

Express 5 differs from Express 4 in that async route handlers propagate errors automatically — no need to wrap in try/catch and call `next(err)`.
