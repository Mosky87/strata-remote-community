![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3ddc84?logo=android&logoColor=white)
![Closed beta](https://img.shields.io/badge/closed%20beta-0ab887)
![Source is private](https://img.shields.io/badge/source-private-111827?logo=github)
![Feedback welcome](https://img.shields.io/badge/feedback-welcome-0ea5e9)

# 📱 Strata Remote

**Your local AI, in your pocket.**

Strata Remote is the Android companion for [Strata](https://github.com/Niko1221/Strata), the local inference engine running on *your* hardware. Streaming chat, tool calls on your phone and a biometric lock — with no cloud relay, no account and no hosted model.

**Status: closed beta.** Access is by sign-up form; testers are added manually. The app source is private during beta — this repository is the public feedback hub and changelog.

[**Join the closed beta**](https://forms.gle/2grJfR9HQ9rFJqhQA) · [Website](https://turtlinbytes.com/strata-remote/) · [Changelog](CHANGELOG.md) · [Report a bug](https://github.com/Mosky87/strata-remote-community/issues) · [Privacy](https://turtlinbytes.com/privacy/)

---

## What you need

- An Android phone running **Android 8.0 or later**.
- A PC running a **Strata server** you control, reachable from the phone on the same LAN — or through a tunnel you set up yourself (e.g. Tailscale or Cloudflare Tunnel) when away from home.
- The Google Play account email you want added to the closed-beta tester list.

There is no hosted model and no TurtlinBytes server in the path: the app talks directly to the server you configure. Strata Remote is built and tested against a Strata server; other endpoints are not a supported configuration during beta.

## ✨ In the current beta

- 💬 **Streaming chat** — answers arrive token by token from your Strata server, with a **Stop** button that really cancels the request.
- 🛠️ **Tool calls on the phone** — the model can ask the phone for the time or a sum, and (with a folder you link) to list or read files inside it, shown inline.
- 📎 **Attachments** — photos, text/code files (inlined, 100 KB cap) or a folder the model browses on demand, safely inside the linked tree.
- 🔗 **QR quick-connect** — scan a host-generated code (address + key) and the form fills itself.
- 🔐 **Biometric lock** — sessions that use an API key ask for biometrics or the device PIN. Credentials stay on the phone, sealed with AES256-GCM in the Android Keystore.
- 🗂️ **On-device history** — chats persist locally (Room) on your phone only; uninstalling the app removes them. History is capped at ten conversations (oldest pruned), with clear-all behind a confirmation.
- 🏷️ **Conversation titles** — generated automatically, and you can rename any chat by hand.
- 📤 **Markdown export** — export the open chat as Markdown.
- 🗄️ **Settings drawer** — resume saved conversations and pick theme and language from one place.
- 🔌 **Session control** — a clear *Connected* label, a Disconnect button, and auto-end after 15 idle minutes.
- 🩺 **Logs & support report** — network calls are timed and logged on-device; you choose what to copy or attach to a support mail. Nothing is uploaded silently.
- 🌗 **Theme and languages** — light/dark/system theme; interface in ten languages (English, Italian, German, Spanish, French, Hindi, Japanese, Portuguese, Russian, Chinese).
- 🚫 **No telemetry, no ads, no third-party SDKs, no account.**

## 🚀 Quick start

1. On your PC, start Strata on your LAN:
   `strata launch --family qwen --model q2_0 --access lan --yes --no-tui`
   (print the key with `strata launch --show-key`).
2. On the phone, on the **same LAN**, open Strata Remote and connect with `http://host:port` + key — or scan the QR code.
3. Chat. The engine stays where it's strongest: your desktop GPU.

Away from home, point the app at a tunnel you control (Tailscale, Cloudflare Tunnel). Do not expose your server directly to the internet.

## 🧪 Join the closed beta

1. Fill in the [sign-up form](https://forms.gle/2grJfR9HQ9rFJqhQA) with the email of your Google Play account, your device/Android version and what you'd like to test.
2. Testers are added manually — allow up to **48 hours**. <!-- CONFERMA MARCO: tempo reale di attivazione -->
3. You'll receive the Google Play opt-in link by email; install from Play like any other app.
4. The beta is **free**. <!-- CONFERMA MARCO: modello prezzo futuro, es. "free during beta" -->
5. You can leave the tester list at any time; just ask, or opt out from Play.

Your form answers are used only to manage the tester list and beta communications — details in the [privacy policy](https://turtlinbytes.com/privacy/).

## 🔒 Privacy, briefly

- The app communicates **only** with the Strata server you configure. No TurtlinBytes intermediary, no analytics, no ads.
- Server address and API key are sealed with AES256-GCM via the Android Keystore.
- Conversations live in a local database on your device.
- Biometrics never leave the device; the camera is used only to scan QR codes, and no image is saved or sent.
- Full policy: https://turtlinbytes.com/privacy/

## 🙋 Help us shape it

The source code is **private** during beta — this repo is the open door:

- 🐞 **Bug?** Open an [issue](https://github.com/Mosky87/strata-remote-community/issues).
- 💡 **Idea?** Issues are welcome for those too.
- 📦 **What changed?** Every release is listed in [CHANGELOG.md](CHANGELOG.md).

No source code lives here, and none will be committed here.

## 🔗 Links

- Website: https://turtlinbytes.com/strata-remote/
- Main project (the engine): https://github.com/Niko1221/Strata
- Privacy policy: https://turtlinbytes.com/privacy/
- Closed beta sign-up: https://forms.gle/2grJfR9HQ9rFJqhQA

---

## 🇮🇹 Italiano

**La tua AI locale, in tasca.** Strata Remote è l'app Android companion di [Strata](https://github.com/Niko1221/Strata): chat in streaming dal server che gira sul tuo PC, tool call sul telefono, allegati foto/file, accoppiamento QR e blocco biometrico. Niente cloud, niente account, nessun modello ospitato da noi: l'app parla direttamente col tuo server, in LAN o tramite un tunnel che configuri tu (Tailscale, Cloudflare).

**Stato: closed beta** (Android 8.0+). L'accesso è tramite [form di iscrizione](https://forms.gle/2grJfR9HQ9rFJqhQA); i tester vengono aggiunti manualmente, entro 48 ore. <!-- CONFERMA MARCO --> La beta è gratuita. Ti serve un PC con un server Strata raggiungibile dal telefono.

Nella beta attuale ci sono anche titoli automatici delle conversazioni con rinomina manuale, export markdown della chat aperta, cronologia limitata a dieci conversazioni (le più vecchie vengono rimosse, con cancellazione totale previa conferma), drawer impostazioni con ripresa delle conversazioni salvate e scelta di tema/lingua, e controllo sessione con indicatore *Connected*, pulsante Disconnect e chiusura automatica dopo 15 minuti di inattività.

- 🐞 Bug o idea: [issue](https://github.com/Mosky87/strata-remote-community/issues)
- 🧪 Iscrizione closed beta: https://forms.gle/2grJfR9HQ9rFJqhQA
- 🔒 Privacy: https://turtlinbytes.com/privacy/
- 📦 Novità a ogni release: [CHANGELOG.md](CHANGELOG.md)

Il codice sorgente è privato in questa fase: questo repository esiste solo per segnalazioni e changelog.
