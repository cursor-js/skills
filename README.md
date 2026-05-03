# Cursor.js Agent Skills

A collection of skills for AI coding agents. Skills are packaged instructions and scripts that extend agent capabilities.

Skills follow the [Agent Skills](https://agentskills.io/) format.

## Available Skills

### cursor-js

Complete guidelines and API references for the `cursor.js` library. Helps AI agents write realistic, human-like virtual cursor simulations for end-to-end testing, frontend automation, and interactive tutorials.

**Use when:**
- Writing end-to-end tests or frontend automation scripts
- Simulating realistic, human-like DOM interactions
- Using `@cursor.js/core` or `@cursor.js/pro` APIs
- Creating interactive UI tutorials
- Extending `cursor.js` with custom plugins

**Topics covered:**
- Core API Actions (`hover`, `click`, `type`, `move`, `waitForEvent`)
- Flow Control (`do`, `if`, `until`, `wait`, `pause`)
- Core Plugins (`IndicatorPlugin`, `RipplePlugin`, `SayPlugin`, `SpeechPlugin`, `ThemePlugin`, etc.)
- Pro Plugins (`TrailPlugin`, `GeminiTTSPlugin`)
- Architecture best practices (Framework agnostic, bypassing React component inputs)
- Queue management (preventing deadlocks and sequence blocking)

## Installation

```bash
npx skills add cursor-js/skills
```

## Usage

Skills are automatically available once installed. The agent will use them when relevant tasks are detected.

**Examples:**
```
Help me write an E2E test using cursor.js
```
```
Simulate a human-like typing effect into a React input using cursor.js
```
```
Add a Framer-like trail effect to my cursor
```

## Skill Structure

Each skill contains:
- `SKILL.md` - Instructions for the agent
- `scripts/` - Helper scripts for automation (optional)
- `references/` - Supporting documentation (optional)

## License

MIT
