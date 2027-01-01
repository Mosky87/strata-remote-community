# Changelog

All notable changes to Strata Remote. For bug reports use Issues;
the source code is private and lives in a private repository.

## 1.0.0 — 2026-12-27, updated 2027-01-01

Closed beta release, updated with the features below already available to
testers in the current 1.0.0 build.

- **Conversation titles** — the model names each chat with a short topic title
  on its first answer; fresh chats wear a timestamp tag (`dd/MM · HH:mm`)
  until then; **✎** renames a conversation by hand.
- **Export** — the open chat can be shared as a markdown file through the
  system share sheet.
- **History cap** — ten saved conversations are kept; saving an eleventh
  prunes the oldest. **Clear** (confirmation dialog) deletes them all.
- **Settings drawer** — saved-conversation list with one-tap resume, theme
  picker (the current choice rides as an emoji on the row), language dropdown,
  About dialog.
- **Session control** — *Connected* label and **Disconnect** button on the
  connect screen; sessions end by themselves after 15 idle minutes, with an
  explanatory notice.
- **Calmer chat header** — title chip on top, model in use below, **Reset** /
  **New** / **Export** actions.
- **Launcher icon** — the adaptive icon wears the refreshed brand mark, padded
  inside the safe zone.
- **CI** — instrumented test job is blocking; actions bumped off Node.js 20.
- Package name `com.turtlinbytes.strataremote` on the TurtlinBytes developer profile.
- UI localized: English by default, Italian on devices set to Italian.
- QR-code connect to a Strata server (address and key included), streaming chat,
  tool calls, biometric lock for sessions that use an API key, Room-backed history.
- Release builds minified and shrunk with R8.
