---
name: cursor-js
description: Use when the user wants to simulate realistic user interactions, write end-to-end tests, frontend automation, or create interactive tutorials using the cursor.js library.
---

# `cursor.js` Skill

`cursor.js` is a library that provides a realistic, human-like virtual cursor for simulating interactions in the DOM without relying on external browser drivers (like Playwright or Cypress). It is framework-agnostic and relies entirely on vanilla JS and native DOM events.

This monorepo handles two main packages:
- `@cursor.js/core`: The main library, cursor instance, and core plugins.
- `@cursor.js/pro`: Advanced plugins (Trail, GeminiTTS).

## Initialization & Core API (`@cursor.js/core`)

Instantiate the `Cursor` class. It has a fully promise-based, chainable API utilizing an internal queue.

```typescript
import { Cursor } from '@cursor.js/core';

const cursor = new Cursor({
  humanize: true, // Use Bezier curves for human-like movement
  speed: 0.5,
  size: 1
});

await cursor
  .hover('#submit-btn')
  .wait(500)
  .click('#submit-btn')
  .type('.search-input', 'Hello World', { delay: 50 });
```

### Action Methods

- `hover(selector: string | Element)`: Moves the virtual cursor to the element and triggers `mouseenter`/hover states. Scrolls into view if needed.
- `click(selector: string | Element)`: Moves to the element, hovers, and triggers native `mousedown`, `mouseup`, and `click`.
- `type(selector: string | Element, text: string, options?: { delay?: number })`: Types text character by character into an input field or textarea.
- `move(x: number, y: number)` or `move(selector: string | Element)`: Moves the cursor to specific coordinates or an element's center without triggering full hover logic.
- `wait(ms: number)`: Pauses the execution sequence for the specified duration.
- `waitForEvent(selector: string | Element, eventName: string)`: Pauses sequence until the specific event occurs on the element.
- `say(text: string, options?: { position?: string; duration?: number })`: Shows a speech bubble near the cursor. (Requires `SayPlugin` installed).

### Flow Control & Logic Methods

The API provides special functions to control the promise queue dynamically:

- `do(actionFn: (cursor: this) => void)`: Enqueues a block of actions directly into the current sequence execution.
- `if(conditionFn: () => boolean, actionFn: (cursor: this) => void)`: Enqueues a conditional block of actions to be parsed at execution time.
- `until(conditionFn: () => boolean, actionFn: (cursor: this) => void)`: Enqueues a block of actions that repeats dynamically until the condition is met.
- `pause()`, `stop()`, `next()`: Controls the sequence execution flow (stopping and then manually resuming via `next()`).

### State & Lifecycle

- `use(plugin: CursorPlugin)`: Installs a plugin into the cursor context.
- `setState(newState: Record<string, any>)`: Merges dynamic state into the cursor (e.g. changing `speed`, `humanize`, `theme`).
- `destroy()`: Cleans up the cursor DOM elements and disables all installed plugins.

## Core Plugins (`@cursor.js/core`)

Core plugins add built-in capabilities that you can attach to the cursor:

```typescript
import { 
  ClickSoundPlugin, 
  IndicatorPlugin, 
  LoggingPlugin, 
  RipplePlugin, 
  ThemePlugin, 
  SayPlugin, 
  SpeechPlugin 
} from '@cursor.js/core';

// Shows a red indicator overlay to find the cursor easily
cursor.use(new IndicatorPlugin({ color: '#ff4757', size: 40 }));

// Plays a sound on click
cursor.use(new ClickSoundPlugin({ volume: 0.5 }));

// Adds material-like ripple effects on click
cursor.use(new RipplePlugin());

// Allows `cursor.say()` visual bubbles
cursor.use(new SayPlugin({ defaultPosition: 'cursor' }));

// Enables Web Speech API TTS for `say()`
cursor.use(new SpeechPlugin({ lang: 'en-US', rate: 1 }));

// Dynamically sets Mac/Windows/Material themes for the physical cursor
cursor.use(new ThemePlugin());

// Logs all cursor events to the console
cursor.use(new LoggingPlugin());
```

## Pro API (`@cursor.js/pro`)

The premium package includes purely advanced plugins that enhance `Cursor` capability.

```typescript
import { TrailPlugin, GeminiTTSPlugin } from '@cursor.js/pro';

// Adds a smooth, Framer-like dragging trail to the cursor
cursor.use(new TrailPlugin({
  length: 40,
  thickness: 20,
  colors: ["#0099FF", "#52BAFF", "#ADE0FF", "#FFFFFF"],
  smoothing: 80
}));

// Generates real TTS audio for `cursor.say()` using AI models instead of browser default
cursor.use(new GeminiTTSPlugin({
  speaker: "alloy",
  style: "default",
  model: "standard",
  language: "en-US"
}));
```

## Architecture Guidelines for Extensions & Contributions

When writing custom plugins or internal extensions for `cursor.js`:

1. **Framework Agnostic**: Always rely purely on native vanilla JS APIs and strict DOM Typings (`HTMLElement`, `MouseEventInit`, etc.). **Do not introduce ecosystem lock-in (e.g., React, Vue).**
2. **Handle React Input Hacks**: When updating input values under the hood, remember that React 16+ overrides input setters. Use bypass mechanisms provided by internal Event Dispatchers (`EventDispatcher.triggerInputEvent`) to trigger reliable input simulations.

### ⚠️ Critical Anti-Pattern: Queue Deadlocks

Cursor.js uses a custom promise chain queue. Note that native queue functions (`await cursor.wait()`) push to the *end* of the master queue and can break if awaited internally mid-execution block.

- **Bad**: Deeply nesting internal `this.wait` promises inside your own plugin `onMove` hooks unless correctly yielding to the main event loop.
- **Good**: Rely on native ES6 `await new Promise((r) => setTimeout(r, ms))` for mid-step logic delays within a custom execution block to prevent sequence deadlining.
