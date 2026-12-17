# Changelog

All notable changes to `@ki-kombinat/delphi-client-js-sdk` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.6] - 2026-12-18

Version 0.1.5 was tagged but never published to npm. Its changes (listed
under 0.1.5 below) are first available on npm in 0.1.6. Upgrade from 0.1.4
directly to 0.1.6.

### Added

- **Channel token refresh** — the session channel asks the server for fresh
  tokens (`tokenRefresh=1`) and keeps the newest one for reconnects, so a channel
  older than the token lifetime can recover after a cut. Servers without this
  feature ignore the request. No change for customer backends.

### Fixed

- **Reconnect replay** — the resume cursor now travels in the connection URL
  (`lastId`). The previous `reconnect` frame could reach the server before it
  listened, which lost the messages sent during the gap.
- **Refused channels** — a channel refused with a 4001–4099 close code now sets
  `lastError` and calls `onError`, and `openSession` replaces such a session
  instead of returning it.
- **WebRTC gateway errors** — gateway and registration failures now report the
  server's `reason` text in the error message. Previously such an error could
  read `[object Object]`.

### Changed

- The package is built with tsup 9. Entry points, file names and the `exports`
  map are unchanged.
- Development dependencies updated and audit overrides raised (no runtime
  dependencies; nothing changes for consumers).

## [0.1.5] - 2026-08-10

### Added

- **Browser Targeted Actions (BTA)** naming and helpers: `createBrowserActionHandler`,
  `publishBrowserContext`, `setNavigationCatalog`.
- **`BrowserContext.readyState` / `navigation`** — host pages can publish current
  location readiness and a links/searchResults catalog for the AI.
- **React example** — two-page BTA demo (`/demo/home`, `/demo/products`) with
  `navigate` / `navigate_current`, `show_alert`, and custom `run_search`.

### Changed

- **`navigate` + `target: '_self'`** now uses the SPA / History path (same as
  `navigate_current`) for backward compatibility with older flow tools.
- `useBrowserAction` / exports document BTA vs BOA (Browser Originated Actions).

## [0.1.4] - 2026-07-27

### Added

- **Text chat sessions** — `mode: 'text'` sessions can send pure text messages
  against `WEB_CHAT` endpoints.
- **Text ↔ voice handoff** — `DelphiClient.upgradeToVoice()` and
  `DelphiClient.downgradeToText()` continue the same runtime `sessionId` across
  text chat and WebRTC voice.
- **Read-aloud playback lifecycle** — `SessionState.audioRequestPending` /
  `audioPlaying`, plus `onAudioPlaybackStart` / `onAudioPlaybackEnd` callbacks
  (also exposed through `useDelphiSession`) so UIs can show a spinner from send
  until browser playback starts and ends.
- **React example** — `TextChatDemo` shows text chat plus optional voice upgrade
  with `VITE_TEXT_CHAT_ENDPOINT_ID`.

### Changed

- **Segmented MP3 read-aloud** — when the server splits TTS into sentence-level
  MP3 segments, the SDK queues and plays them as one logical response;
  `audioDone()` still resolves once for the full reply.
- **Interruptible playback** — a new `readAloud` / audio browser-action request
  immediately stops the currently playing audio and resets the playback queue
  so the fresh response starts without waiting. Interrupted playback is cancelled
  gracefully and does not surface a playback error.

### Fixed

- **Weak cryptography** — `randomString` now uses `crypto.getRandomValues`
  instead of `Math.random`.

## [0.1.3] - 2026-05-12

### Changed

- **Session map is keyed by `endpointId` + `SessionMode`** — the same endpoint
  can hold a `voice_conversation` speaker and a `listen` subscriber at once,
  each with its own token, `sessionId`, and channel WebSocket. `getSession` now
  accepts an optional `mode`; omitting it returns an arbitrary match for that
  endpoint (avoid when multiple modes are open). `endSession(endpointId)` still
  closes every mode for that endpoint; pass `endSession(endpointId, mode)` to
  close one.

### Fixed

- **Voice session open** — `telproDomain` and `webrtcGatewayUrl` are required
  and validated **before** the client caches a `voice_conversation` entry, so
  failed token responses do not wedge retries. `startCall` clears preparing
  state when `openSession` throws; if runtime state is missing gateway
  metadata (e.g. after upgrading from an older SDK), `startCall` attempts
  recovery via `endCall` before surfacing errors.

### Updated

- **React** — `useDelphiSession` resolves `getSession(endpointId, mode)` so hooks
  align with the mode-specific map.
- **Examples** — interpretation listener avoids duplicate `listen` subscriptions
  on repeated clicks; read-aloud “End session” closes `audio_playback` only.

## [0.1.2] - 2026-05-10

### Added

- **Interpretation speaker / listener** — `SessionMode` `'listen'`,
  `DelphiClient.listen()`, `SessionClient.listen()`, and `ListenOptions` for
  subscribing to TelPhi interpretation streams (replay + live). Speaker side
  uses `voice_conversation` with `BrowserContext.role: 'speaker'`; listener
  uses `'listen'` with `role: 'listener'` and matching `identifier` / scope.

Published under the npm scope **`@ki-kombinat`**.

## [0.1.0]

Initial release. See the [README](./README.md) for the full API surface.
