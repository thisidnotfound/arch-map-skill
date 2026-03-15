# arch-map — Claude Code Skill

A Claude Code skill that builds a structured architecture map of a codebase at the start of a session — entry points, data flows, key abstractions, and external dependencies — so Claude navigates and modifies code intelligently instead of exploring blindly.

## The Problem It Solves

Without context, Claude explores codebases reactively — reading files as it stumbles into them, making assumptions about structure, sometimes working in the wrong layer or missing that a pattern already exists. This leads to inconsistent code, duplicated logic, and changes that don't fit the architecture.

`arch-map` builds the mental model upfront: one structured pass that reveals how the system is organized, how data flows through it, and where everything lives. Every subsequent action in the session is grounded in that map.

## What It Produces

```
## Architecture Map: [Project Name]

### Stack
- Runtime, framework, database, key dependencies

### Entry Points
- Where execution begins for each concern (API, CLI, workers, etc.)

### Directory Layout
- What each directory is responsible for

### Core Data Flow
- End-to-end trace of the most important operation in the system

### Key Abstractions
- Base classes, shared patterns, layering conventions

### External Dependencies
- Every external service the system talks to and where

### Test Layout
- Test framework, locations, coverage approach

### Key Files to Know
- The files that matter most for understanding and modifying this system
```

## Installation

```bash
mkdir -p ~/.claude/skills/arch-map
cp SKILL.md ~/.claude/skills/arch-map/SKILL.md
```

Or clone:

```bash
git clone https://github.com/thisidnotfound/arch-map-skill ~/.claude/skills/arch-map
```

## Usage

### Automatic
Triggers when starting work on an unfamiliar codebase or when asked to understand how something works.

### Manual
```
/arch-map
/arch-map src/payments/
/arch-map authentication flow
```

## Requirements

- [Claude Code](https://claude.ai/code) CLI

## License

MIT
