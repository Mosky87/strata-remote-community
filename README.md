<p align="center">
  <img src="https://img.shields.io/badge/Android-8.0%2B-34d399?logo=android&logoColor=white" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/release-1.0.0-0ab887" alt="Release 1.0.0">
  <img src="https://img.shields.io/badge/source-private-111827?logo=github" alt="Source is private">
  <img src="https://img.shields.io/badge/feedback-welcome-f59e0b" alt="Feedback welcome">
</p>

<h1 align="center">📱 Strata Remote</h1>

<p align="center"><b>Your local AI, in your pocket.</b><br>
The Android companion for <a href="https://github.com/Niko1221/Strata">Strata</a>:
streaming chat, tool calls on your phone, and a biometric lock — all pointed at
the models running on <i>your</i> hardware.</p>

<p align="center">
  <a href="https://turtlinbytes.com/strata-remote/"><b>Website</b></a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/Mosky87/strata-remote-community/issues">Report a bug</a> ·
  <a href="https://forms.gle/2grJfR9HQ9rFJqhQA">Join the beta</a>
</p>

---

## ✨ What the app does

- 💬 **Streaming chat** — answers arrive token by token from your Strata
  server, with a **Stop** button that really cancels the request.
- 🛠️ **Tool calls on the phone** — the model can ask the phone for the time or
  a sum, and (with a linked folder) to list or read files inside it.
- 📎 **Attachments** — photos, text/code files (inlined, 100 KB cap) or a
  whole **folder** the model browses on demand, safely inside the tree.
- 🔗 **QR quick-connect** — scan a host-generated code (address + key) and the
  form fills itself.
- 🔐 **Biometric lock** — sessions that use an API key ask for biometrics or
  the device PIN, once per session. Credentials stay on the phone, sealed with
  AES256-GCM in the Android Keystore.
- 🏷️ **Conversation titles** — the model names each chat on its first answer;
  a fresh chat wears a timestamp tag until then; **✎** renames by hand.
- 📤 **Export** — share the open chat as a markdown file, attachments included.
- 🗂️ **History that behaves** — Room-persisted chats, ten kept with the oldest
  pruned, one-tap resume from the drawer, clear-all behind a confirmation.
- 🌗 **Your look, your language** — light/dark/system theme and ten languages
  (English, Italian, German, Spanish, French, Hindi, Japanese, Portuguese,
  Russian, Chinese), switchable from the drawer.
- **🔌 Session control** — a *Connected* label and a Disconnect button; the
  session also ends by itself after 15 idle minutes, and the app tells you so.
- 🩺 **Logs & support report** — every network call timed and logged on-device;
  copy the tail or open a support mail draft with it attached. Nothing is
  uploaded silently.

## 🚀 Quick start

1. On your PC: `strata launch --family qwen --model q2_0 --access lan --yes --no-tui`
   (print the key with `strata launch --show-key`).
2. On the phone, in the **same LAN**: install Strata Remote and connect with
   `http://host:port` + key — or scan the QR.
3. Chat. The engine stays where it's strongest: your desktop GPU.

## 🙋 Help us shape it

The source code is **private** — this repo is the open door:

- 🐞 **Bug?** Open an [issue](https://github.com/Mosky87/strata-remote-community/issues)
  or use the [feedback form](https://forms.gle/A9ZcDfmDzTsJWYnk9).
- 💡 **Idea?** Same places: issues and the feedback form love both.
- 🧪 **Want early builds?** [Closed beta sign-up](https://forms.gle/2grJfR9HQ9rFJqhQA).
- 📦 **What changed?** Every release is listed in [CHANGELOG.md](CHANGELOG.md).

No source code lives here, and none will ever be committed here.

## 🔗 Links

- Website: <https://turtlinbytes.com/strata-remote/>
- Main project (the engine): [Strata](https://github.com/Niko1221/Strata)
- Privacy policy: <https://turtlinbytes.com/privacy/>

---

<h2 align="center">🇮🇹 Italiano</h2>

**La tua AI locale, in tasca.** Hub pubblico per
[Strata Remote](https://turtlinbytes.com/strata-remote/), l'app Android
companion di [Strata](https://github.com/Niko1221/Strata): chat in streaming,
tool calls sul telefono, blocco biometrico, titoli delle conversazioni, export
markdown, cronologia persistente e dieci lingue.

- 🐞 Bug o idea: [issue](https://github.com/Mosky87/strata-remote-community/issues)
  o [form di feedback](https://forms.gle/A9ZcDfmDzTsJWYnk9)
- 🧪 Build anticipate: [iscrizione closed beta](https://forms.gle/2grJfR9HQ9rFJqhQA)
- 📦 Novità a ogni release: [CHANGELOG.md](CHANGELOG.md)

Il codice sorgente è privato: questo repository esiste solo per segnalazioni e
changelog, e qui non finirà mai codice.