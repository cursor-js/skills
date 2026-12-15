---
name: cursor-js
description: Use when the user wants to simulate realistic user interactions, write end-to-end tests, frontend automation, or create interactive tutorials using the cursor.js library.
---

# `cursor.js` Skill

`cursor.js` is a framework-agnostic browser automation library for human-like cursor movement, DOM interactions, guided demos, and interaction overlays. It works with native DOM APIs instead of external browser drivers, so it fits product demos, onboarding flows, lightweight automation, and visual interaction scripts.

This monorepo currently exposes:

- `@cursor.js/core`: The `Cursor` runtime, queue/flow-control API, event system, built-in plugins, and TTS providers for narration.
- `@cursor.js/plugins`: Extra visual, handoff, and floating-positioning plugins plus cursor themes (formerly the paid `@cursor.js/pro`).
- `@cursor.js/tts`: The server side of narration: a request handler for `ttsEndpoint()` with Gemini and OpenAI adapters.

Everything is free and MIT-licensed.
- React UI registry blocks: installable React components such as `CursorPlayer`, published through the docs registry at `https://cursorjs.com/r/...`.

## Install `@cursor.js/core`

```bash
pnpm add @cursor.js/core
```

You can also use:

```bash
npm install @cursor.js/core
```

## Install React UI blocks

Cursor.js also ships installable React UI blocks in a shadcn-style registry. These are not locked widgets; they copy real source files into the user's app.

Install the current `CursorPlayer` block with:

```bash
pnpm dlx shadcn@latest add https://cursorjs.com/r/cursor-player.json
```

The current registry block copies:

- `@components/cursor-player.tsx`
- `@hooks/use-cursor-player.ts`

Peer dependencies:

```bash
pnpm add @cursor.js/core lucide-react
```

If the user already has shadcn `button`, keep the generated imports as-is. Otherwise adjust the button import paths to match the app's component structure.

## React UI (`CursorPlayer`)

`CursorPlayer` is the current free React UI surface. It wraps a real `Cursor` instance and provides a composable playback UI for demos.

### Compound parts

- `CursorPlayer`: Root provider that owns cursor lifecycle.
- `CursorPlayer.Cursor`: Visible spawn anchor for the waiting cursor.
- `CursorPlayer.PlayPause`: Single button that starts, resumes, and pauses the demo.
- `CursorPlayer.PlayIcon`: Visible when the player is idle or complete.
- `CursorPlayer.PauseIcon`: Visible while the player is running.
- `CursorPlayer.StopButton`: Resets the player back to the waiting preview.

### `CursorPlayer` root props

- `createCursor(anchorElement)`: Creates and configures the real `Cursor` instance.
- `buildSequence(cursor, anchorElement)`: Appends the demo sequence to that cursor instance.
- `onError?`: Optional error callback.

### `CursorPlayer.Cursor`

- Uses the real rendered size of the element as the preview frame.
- Automatically scales the waiting cursor to fit that frame.
- Uses the inner hotspot point as `Cursor.startPoint`.
- Supports `hotspot?: 'top-left' | 'center' | { x: number; y: number }`.

### `CursorPlayer` behavior notes

- Waiting preview: The cursor is created immediately and shown at the anchor in a scaled preview mode.
- Playback start: The cursor restores its real runtime size before movement begins.
- Pause: The cursor stays at its runtime size; preview scaling should not re-apply while paused.
- Completion: The player restores the waiting preview at the anchor automatically instead of manually moving the cursor back in user code.

### React UI example

```tsx
import { Cursor } from '@cursor.js/core';
import { Pause, Play } from 'lucide-react';
import { CursorPlayer } from '@/components/cursor-player';

function createSignupCursor(anchorElement: HTMLElement) {
  return new Cursor({
    humanize: true,
    speed: 0.7,
    startPoint: anchorElement,
  });
}

function buildSignupSequence(cursor: Cursor) {
  cursor
    .hover('#email')
    .type('#email', 'hello@cursorjs.com', { delay: 50 })
    .click('#join')
    .wait(350);
}

export function DemoLauncher() {
  return (
    <CursorPlayer createCursor={createSignupCursor} buildSequence={buildSignupSequence}>
      <CursorPlayer.Cursor className="size-5" />

      <CursorPlayer.PlayPause aria-label="Play or pause signup flow">
        <CursorPlayer.PlayIcon asChild>
          <Play className="size-4 fill-current" />
        </CursorPlayer.PlayIcon>
        <CursorPlayer.PauseIcon asChild>
          <Pause className="size-4 fill-current" />
        </CursorPlayer.PauseIcon>
      </CursorPlayer.PlayPause>

      <CursorPlayer.StopButton />
    </CursorPlayer>
  );
}
```

## `@cursor.js/core` Public API

### Main exports

```typescript
import {
  Cursor,
  GhostCursor,
  EventDispatcher,
  SoundPlugin,
  ClickSoundPlugin,
  IndicatorPlugin,
  LoggingPlugin,
  PromptPlugin,
  RipplePlugin,
  SayPlugin,
  SpeechPlugin,
  ThemePlugin,
  ttsEndpoint,
  ttsStatic,
  createSpeechKey,
} from '@cursor.js/core';
```

### `Cursor` options

- `speed?: number`: Movement speed multiplier. At `1` a move takes about 0.3 to 0.8 seconds depending on the distance, at `0.5` twice as long. Default is `0.5`.
- `humanize?: boolean`: Moves along a human-like path. With `false` the cursor jumps to its target. Default is `true`.
- `moveDuration?: number | ((distance: number) => number)`: Exact time of a move in milliseconds; replaces the time that `speed` gives. Needs `@cursor.js/core` 0.10.2 or later.
- `reducedMotion?: 'auto' | 'calm' | 'ignore'`: Motion for people who prefer reduced motion. `'auto'` (default) follows the system setting with a short, straight glide. Do not use `humanize: false` for this, because the cursor would disappear and reappear. Needs `@cursor.js/core` 0.10.2 or later.
- `size?: number`: Scales the rendered cursor. Default is `1`.
- `position?: 'absolute' | 'fixed'`: Default `'absolute'` places the cursor on the page. Use `'fixed'` when the `<body>` has an offset or scrolls itself. The cursor follows the element it hovers in both cases.
- `zIndex?: number`: Default `999999`. Raise it when the app has higher overlays.
- `startPoint?: { x: number; y: number } | Element | string`: Sets the initial visible spawn position. If omitted, the cursor starts from the viewport center.

### `Cursor` methods

- `hover(selectorOrElement)`: Moves to an element, scrolls it into view if needed, and hovers it with the pointer and mouse events of a real mouse, so tooltips and hover menus open. CSS `:hover` cannot be scripted: the element gets the class `actor-hover`, so add it to hover styles (Tailwind CSS 4: `@custom-variant hover (&:is(:hover, .actor-hover));`).
- `click(selectorOrElement)`: Hovers, waits briefly, then presses and releases like a real mouse. Menus and selects from Radix UI, React Aria and Headless UI open. Disabled controls get no click. Native `<select>` lists and file dialogs do not open, because browsers require trusted events.
- `type(selectorOrElement, text, { delay? })`: Clicks the field and types character by character.
- `move(x, y)` / `move(selectorOrElement)`: Moves the cursor without full hover logic.
- A selector with several matches goes to the first visible one; hidden tabs and `inert` parts are skipped.
- Every step accepts a function that returns an element (core 1.2). It is called when the step runs, so use it for elements that do not exist yet.
- `hover()`, `move()`, `waitFor()` and `startPoint` also accept a place without an element (core 1.2): a function that returns `{ x, y, width, height }` in window coordinates or `null`, or an object with `getBoundingClientRect()`. Use it for controls inside iframes and marks on a canvas. What is below gets no events, so `cursor.hover(() => control.getBoundingClientRect())` shows a control without opening its tooltip or submenu.
- The cursor stays on its target when the page scrolls or its layout changes. When the target is hidden or removed, it stays where it is.
- `wait(ms)`: Pauses the queue for a duration.
- `waitFor(selectorOrElement, { state?, timeout? })`: Waits until an element is `'visible'` (default), `'attached'` or `'hidden'`. Fails after 10 seconds by default. Prefer it to a guessed `wait(ms)` after a click that opens or loads something.
- `waitForPress(selectorOrElement)`: Shows a control and waits until the person presses it with a mouse, touch or keyboard. The core of a guided tour. It also hears presses of menus and selects that never end in a `click`, waits for a control that appears later, and has no time limit (`next()` skips it). A `say()` bubble fades after a moment, so pass a long `duration` to keep it while the person thinks.
- `waitForEvent(selectorOrElement, eventName)`: Pauses the queue until the event reaches the target, which may appear later. Do not use it with `'click'` to wait for a person; use `waitForPress()`.
- `finished`: A promise for the sequence. Write `await cursor.click('#save').finished`. It rejects when a step fails. The steps behind the failed one are skipped, and steps added afterwards run again (core 1.3; before, the cursor stopped for good). Since 1.0 a cursor is not a promise: `await cursor.click('#save')` without `.finished` goes on at once, so never write it. An `async` function can return a cursor.
- `do(fn)`: Builds a sub-sequence inline at execution time.
- `if(condition, fn)`: Conditionally appends actions.
- `until(condition, fn)`: Repeats a block until the condition becomes true.
- `pause()` / `play()` / `stop()` / `next()`: Controls queue playback.
- `use(plugin)`: Installs a plugin.
- `getPlugin(name)`: Returns an installed plugin by name.
- `removePlugin(name)`: Removes an installed plugin by exact plugin name.
- `setState(state)`: Merges runtime state and notifies plugins.
- `on(event, callback)` / `off(event, callback)`: Subscribes to internal cursor events.
- `emit(event, ...args)` / `emitAsync(event, ...args)`: Emits sync or async events for plugin coordination.
- `destroy()`: Cleans up the cursor and all installed plugins.

### Plugin-provided core methods

These methods exist only after their plugin is installed:

- `cursor.say(text, options?)`: Added by `SayPlugin`.
- `cursor.prompt(message, options?)`: Added by `PromptPlugin`.

## Built-in plugins (`@cursor.js/core`)

### `SoundPlugin`

Adds click and typing sounds. Use it when demos should feel tactile without relying on a separate media pipeline.

Options:

- `volume?: number`
- `clickSoundUrl?: string`
- `typingSoundUrl?: string`
- `useSynthesizerFallback?: boolean`

### `ClickSoundPlugin` (deprecated)

Legacy click-only sound plugin. It still works, but new code should prefer `SoundPlugin` because it supports both click and typing audio.

Options:

- `volume?: number`
- `soundUrl?: string`

### `IndicatorPlugin`

Shows a slim viewport indicator when the virtual cursor moves above or below the visible screen. This is useful in long pages or demos where the cursor temporarily leaves the viewport.

Options:

- `color?: string`
- `size?: number`

### `RipplePlugin`

Draws a ripple animation at the click point. It is a lightweight way to make clicks legible in recordings and tutorials.

Options:

- `color?: string`
- `duration?: number`
- `size?: number`

### `ThemePlugin`

Replaces the default cursor SVG with themed cursor variants and can auto-switch between `default`, `pointer`, and `text`. It is the main styling layer for the visible cursor itself.

Constructor shape:

- `new ThemePlugin(themePack?, options?)`

Options:

- `auto?: boolean`

Built-in cursor factories:

- `ThemePlugin.cursors.default(options?)`
- `ThemePlugin.cursors.pointer(options?)`
- `ThemePlugin.cursors.text(options?)`

Factory options:

- `colors?.primary?: string`
- `colors?.outline?: string`

The default is dark with a light outline (neon green before 1.1). To follow the light and dark theme of the app, pass its CSS variables: `{ colors: { primary: 'var(--foreground)', outline: 'var(--background)' } }`. For cursors in the style of macOS, Windows or Figma, import single ones from `@cursor.js/plugins/cursors`; only those end up in the bundle.

### `SayPlugin`

Adds `cursor.say()` speech bubbles. It is useful for tooltips, narration, onboarding hints, and simple character-like UI guidance.

Plugin options:

- `autoSpeak?: boolean`
- `defaultPosition?: 'cursor' | 'bottom' | 'center' | 'subtitle'`
- `positioner?: SayPositioner`

`cursor.say()` options:

- `duration?: number`
- `requireClick?: boolean`
- `position?: 'cursor' | 'bottom' | 'center' | 'subtitle'`
- `speak?: boolean`
- `waitUntilFinished?: boolean`

### `SpeechPlugin`

Speaks every `cursor.say()`, `cursor.prompt()` and `cursor.waitForUser()` message. By default it uses the browser's Web Speech API; with `tts` providers it plays audio from any voice service, falling back to the browser voice. See "Narration with TTS providers" below.

Options:

- `enabled?: boolean`
- `mode?: 'queue' | 'interrupt' | 'overlap'`
- `lang?: string`
- `rate?: number` (browser voice)
- `pitch?: number` (browser voice)
- `volume?: number`
- `voiceName?: string` (browser voice)
- `waitUntilFinished?: boolean`
- `tts?: TTSProvider | TTSProvider[]`
- `voice?: string` (sent to TTS providers)
- `fallback?: 'browser' | false`
- `timeout?: number`

### `PromptPlugin`

Adds `cursor.prompt()` overlays with buttons or custom rendering. It works well for guided demos, pauses that need a user decision, or inline confirmation steps.

Plugin options:

- `defaultPosition?: 'cursor' | 'bottom' | 'center' | 'subtitle'`
- `positioner?: PromptPositioner`

`cursor.prompt()` options:

- `buttons?: { label: string; onClick?: (() => void) | 'continue'; type?: 'primary' | 'secondary' | 'danger' }[]`
- `position?: 'cursor' | 'bottom' | 'center' | 'subtitle'`
- `render?: (container, resolve) => void`
- `waitUntilFinished?: boolean`

### `LoggingPlugin`

Logs cursor lifecycle and interaction activity to the console. It is mainly useful during debugging, plugin development, and behavior inspection.

Options:

- `level?: 'debug' | 'info' | 'warn' | 'error'`: The least important messages to show (works since core 1.4). `'debug'` (default) shows everything, `'info'` what the cursor hovers, clicks and types, `'warn'` clicks on disabled or hidden elements, `'error'` failed steps with the reason. Suggest `'warn'` to find out why a sequence does not do what it should.

## Extra plugins (`@cursor.js/plugins`)

```bash
pnpm add @cursor.js/plugins
# FloatingPlugin also needs @floating-ui/dom
```

```typescript
import {
  FloatingPlugin,
  OutlinePlugin,
  ParticlePlugin,
  SpotlightPlugin,
  TrailPlugin,
  WaitForUserPlugin,
} from '@cursor.js/plugins';
```

### `TrailPlugin`

Renders a smooth trailing line behind the cursor. It is ideal for polished demos, landing-page motion, and "show the path" storytelling.

Options:

- `length?: number`
- `thickness?: number`
- `color?: string`
- `colors?: string[]`
- `smoothing?: number`
- `fadeDuration?: number`

### `ParticlePlugin`

Creates click-burst particles around the cursor. Use it when interactions should feel more playful, celebratory, or game-like.

Options:

- `size?: number`
- `color?: string`
- `duration?: number`
- `particleCount?: number`
- `scatterDistance?: number`

### `OutlinePlugin`

Animates the cursor around a target element as a circle or underline. This is useful for emphasis, tutorials, callouts, and "look here" moments.

Options:

- `duration?: number`
- `resolution?: number`
- `loopCount?: number`
- `type?: 'circle' | 'underline'`

Adds helper methods:

- `cursor.outlineCircle(selector, options?)`
- `cursor.outlineUnderline(selector, options?)`

### `SpotlightPlugin`

Highlights a target with a framed spotlight and optional dimmed backdrop. It is a reusable focus layer that works well alone or together with `WaitForUserPlugin`.

Options:

- `backdrop?: boolean`
- `padding?: number`
- `borderRadius?: number`
- `borderColor?: string`
- `backdropColor?: string`

Adds helper methods:

- `cursor.spotlight(target, options?)`
- `cursor.removeSpotlight()`

### `FloatingPlugin`

Provides Floating UI based positioning for `SayPlugin`, `PromptPlugin`, and `WaitForUserPlugin`. Use it when cursor-relative overlays should flip, shift, or stay aligned as layout changes.

Shared floating options:

- `placement?: Placement`
- `strategy?: Strategy`
- `offset?: number`
- `crossAxisOffset?: number`
- `padding?: number`
- `flip?: boolean`
- `fallbackPlacements?: Placement[]`
- `shift?: boolean`
- `autoUpdate?: boolean`
- `middleware?: Middleware[]`

Plugin options:

- `say?: boolean | FloatingPositionerOptions`
- `prompt?: boolean | FloatingPositionerOptions`
- `waitForUser?: boolean | FloatingPositionerOptions`

Helpers:

- `createFloatingSayPositioner(options?)`
- `createFloatingPromptPositioner(options?)`
- `createFloatingWaitForUserPositioner(options?)`

### `WaitForUserPlugin`

Adds `cursor.waitForUser()` so a scripted flow can pause until the real user clicks, types, confirms, satisfies a predicate, or resumes manually. It is the most useful plugin for interactive demos, guided tours, and collaborative "your turn" moments.

Plugin options:

- `defaultPosition?: 'cursor' | 'bottom' | 'center' | 'subtitle'`
- `defaultSpeak?: boolean`
- `positioner?: WaitForUserPositioner`

`cursor.waitForUser()` options:

- `message?: string`
- `target?: string | HTMLElement`
- `event?: string`: A DOM event name, or `'press'` for any press with a mouse, touch or keyboard. Use `'press'` for buttons, menus and selects, because many of them open without a `click`.
- `position?: 'cursor' | 'bottom' | 'center' | 'subtitle'`
- `predicate?: (context) => boolean | Promise<boolean>`
- `timeout?: number`
- `pollInterval?: number`
- `showOverlay?: boolean`
- `speak?: boolean`
- `waitUntilFinished?: boolean`
- `speech?: { waitUntilFinished?: boolean; ... }`
- `spotlight?: boolean`
- `backdrop?: boolean`
- `targetPadding?: number`
- `spotlightBorderRadius?: number`
- `pauseEffects?: boolean`
- `resumeLabel?: string`
- `cancelLabel?: string`
- `onResume?: (result, context) => void`
- `onTimeout?: (context) => void`
- `onCancel?: (result, context) => void`

Plugin methods:

- `plugin.resume(value?)`
- `plugin.cancel(value?)`

## Narration with TTS providers (`@cursor.js/core` + `@cursor.js/tts`)

`SpeechPlugin` tries its `tts` providers in order and plays the first audio; otherwise it uses the browser voice (`fallback: false` stays silent).

```typescript
import { Cursor, SayPlugin, SpeechPlugin, ttsEndpoint, ttsStatic } from '@cursor.js/core';

const cursor = new Cursor()
  .use(new SayPlugin())
  .use(new SpeechPlugin({ voice: 'Aoede', tts: [ttsStatic('/voices'), ttsEndpoint('/api/tts')] }));
```

- `ttsEndpoint(url, { headers?, fetch? })`: `POST { text, lang, voice, options }`; the server answers with an `audio/*` body, JSON `{ url }`, or `204` to pass.
- `ttsStatic(baseUrl, { extension?, fetch? })`: plays `<baseUrl>/<key>.<extension>` (default `mp3`), where `key` is `createSpeechKey({ text, lang, voice, options })`.
- A custom provider is `async ({ text, lang, voice, options, key, signal }) => url | Blob | ArrayBuffer | Response | null`.
- Per line: `cursor.say(text, { speech: { voice, lang, style, waitUntilFinished } })`; extra keys reach providers as `options`.

Server side (Next.js route handler, Hono, Bun, Deno, Workers):

```typescript
import { createTTSHandler, memoryCache } from '@cursor.js/tts';
import { gemini } from '@cursor.js/tts/gemini'; // or openai from '@cursor.js/tts/openai'

export const POST = createTTSHandler({
  synthesize: gemini({ apiKey: process.env.GEMINI_API_KEY!, voice: 'Aoede' }),
  cache: memoryCache(),
});
```

Options: `synthesize`, `cache`, `maxTextLength` (default 500), `defaultLang`, `allowedOrigins`, `authorize`. `fileCache(dir)` from `@cursor.js/tts/fs` writes `<key>.<ext>` files: record lines in development into `public/voices`, then serve them with `ttsStatic('/voices')` in production without an API key.


## Example: plain HTML app with `@cursor.js/core`

Use a simple module entry and let the page trigger a short guided flow.

### `index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>cursor.js demo</title>
    <style>
      body {
        font-family: sans-serif;
        padding: 48px;
      }

      .stack {
        display: grid;
        gap: 12px;
        max-width: 360px;
      }

      input,
      button {
        font: inherit;
        padding: 12px 14px;
      }
    </style>
  </head>
  <body>
    <div class="stack">
      <input id="email" type="email" placeholder="Email address" />
      <button id="join">Join waitlist</button>
    </div>

    <script type="module" src="/main.ts"></script>
  </body>
</html>
```

### `main.ts`

```typescript
import {
  Cursor,
  IndicatorPlugin,
  PromptPlugin,
  SayPlugin,
  SoundPlugin,
  ThemePlugin,
} from '@cursor.js/core';

const cursor = new Cursor({
  humanize: true,
  speed: 0.7,
  startPoint: '#join',
});

cursor.use(new ThemePlugin());
cursor.use(new IndicatorPlugin({ color: '#ff6a3d', size: 48 }));
cursor.use(new SoundPlugin({ volume: 0.2 }));
cursor.use(new SayPlugin({ defaultPosition: 'bottom' }));
cursor.use(new PromptPlugin({ defaultPosition: 'center' }));

async function runDemo() {
  await cursor
    .say('Welcome. I will show you the signup flow.', {
      position: 'bottom',
      waitUntilFinished: true,
    })
    .hover('#email')
    .type('#email', 'hello@cursorjs.com', { delay: 60 })
    .say('Now we can continue.', { position: 'cursor' })
    .prompt('Ready to submit?', {
      buttons: [
        { label: 'Continue', onClick: 'continue', type: 'primary' },
        { label: 'Cancel', type: 'secondary' },
      ],
    })
    .click('#join')
    .say('Done.', { position: 'subtitle', waitUntilFinished: true }).finished;
}

void runDemo();
```

## Guidance for implementation work

- Prefer `@cursor.js/core` when the user needs the main runtime, built-in plugins, or queue behavior.
- Use `@cursor.js/plugins` when the user needs `WaitForUserPlugin`, `FloatingPlugin`, `TrailPlugin`, `ParticlePlugin`, `OutlinePlugin`, `SpotlightPlugin`, or the cursor themes.
- For high-quality narration, give `SpeechPlugin` TTS providers (`ttsStatic`, `ttsEndpoint`) and keep voice-service API keys on the server with `@cursor.js/tts`. For public pages, prefer pre-generated files with `ttsStatic`.
- When documenting or implementing `say`, `prompt`, or `waitForUser`, mention both the base plugin and the optional `FloatingPlugin` provider path when floating placement matters.
- Keep terminology and code examples in English.
- For internal async waits inside plugin logic, use raw `setTimeout` promises instead of recursively calling `this.wait()` from within running queue steps.
- If input simulation is involved, preserve the React-compatible setter behavior in `EventDispatcher`.
