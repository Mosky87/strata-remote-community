# Strata Remote — press & community kit

Everything a blog, channel or community post needs about **Strata Remote**, in one page. Copy freely; credit is welcome, not required.

**One-liner:** *Your local AI, in your pocket.*

**What it is:** Strata Remote is the Android companion for [Strata](https://github.com/Niko1221/Strata), the open-source local inference engine. It turns the model you serve at home into a private chat app on your phone: streaming answers, tool calls executed on the phone, photo and file attachments — all over your LAN or a tunnel you control (Tailscale, Cloudflare). No cloud, no account, no token metering, no hosted model: your hardware, your model.

**Status:** closed beta 1.0.0 (2026-12-27). Testers join through a sign-up form and are added manually (allow up to 48 hours). <!-- CONFERMA MARCO: tempo attivazione --> A public Google Play listing is in preparation; there is no public download yet.

**Facts at a glance**

|  |  |
| --- | --- |
| Platform | Android 8.0+ (API 26), phone |
| Status | Closed beta 1.0.0 — sign-up form, manual tester activation |
| Price | Free during beta <!-- CONFERMA MARCO: modello futuro --> |
| Source | Private during beta; public feedback hub and changelog |
| Server required | Your own Strata server, reachable on LAN or via your tunnel. Other endpoints are not a supported beta configuration |
| Languages | English, Italian, German, Spanish, French, Hindi, Japanese, Portuguese, Russian, Chinese |
| Privacy | No telemetry/ads/third-party SDKs; history on-device; API keys sealed AES256-GCM in Android Keystore; biometric gate on key-protected sessions; app talks only to your server |
| Setup | `strata launch --family qwen --model q2_0 --access lan --yes --no-tui`, then type the address or scan a QR |
| Beta sign-up | https://forms.gle/2grJfR9HQ9rFJqhQA |
| Privacy policy | https://turtlinbytes.com/privacy/ |

## Screenshots

|  |  |
| --- | --- |
| ![Connect screen](assets/screenshots/connect.png) | ![Chat with a tool call](assets/screenshots/chat-tool-call.png) |
| Connect: LAN address, QR pairing, served models with load state. | Chat: streamed answer with a `get_current_time` tool call. |
| ![Attachments menu](assets/screenshots/attachments.png) | |
| Attach a photo, a text file, or link a folder for context. | |

<!-- NOTA: settings-drawer.png mostra feature Unreleased (drawer, history max 10, titolo auto):
     non usarla finché la prossima build non è rilasciata, oppure didascalia "next build preview". -->

## Feature list — in the current beta (1.0.0)

- Streaming chat with a Stop button that really cancels the request.
- Tool calls executed on the phone (time, sums, list/read inside a linked folder), rendered inline.
- Attachments: photo, text/code file inlined (100 KB cap), folder linked as on-demand context.
- QR pairing: address + key encoded once, scanned once.
- Biometric/PIN gate for sessions that use an API key; keys sealed (AES256-GCM, Android Keystore).
- On-device chat history (Room); nothing leaves the phone except traffic to your server.
- On-device logs and support report you choose to share. No telemetry, no ads, no account.
- Light/dark/system theme; interface in ten languages.

## Coming in the next build (not shipped yet)

- Auto-generated conversation titles, editable by hand.
- Markdown export of a conversation.
- History capped at ten sessions, oldest pruned, clear-all with confirmation.
- Settings drawer: saved-conversation resume, theme/language pickers.
- Session control: Connected/Disconnect, auto-end after 15 idle minutes.

## Ready-to-post copy

> Disclosure note for whoever posts: say you're the developer / affiliated where community rules require it, and adapt the text to your own words.

### Reddit — r/LocalLLaMA

> **Title:** I built an Android client for the Strata server running on my PC — streaming, phone tool calls, QR pairing, no cloud (closed beta)
>
> **Body:** Disclosure: I'm the developer, and the app source is private during beta (feedback hub and changelog are public). Strata Remote (Android 8.0+) talks straight to a Strata server on your LAN or tunnel: token-by-token streaming with a Stop that cancels, tool calls executed on the phone, photo/file attachments, QR pairing, biometric lock for API-key sessions, history only on-device, no telemetry and no account. You need your own Strata server — there's no hosted model. It's a closed beta via a short form; I add testers manually, usually within 48 hours. Hub/changelog/beta: https://github.com/Mosky87/strata-remote-community · Site: https://turtlinbytes.com/strata-remote/

### Reddit — r/SideProject / r/droidappshowcase

> **Title:** Strata Remote: a private Android chat app for the AI you run at home
>
> **Body:** No account, no cloud, no subscription in beta: it talks to the Strata server on your own PC, streams answers, runs tool calls on the phone and seals your API key in the Android Keystore. Closed beta (free) — sign-up form and feedback hub: https://github.com/Mosky87/strata-remote-community

### Discord / community showcase (ask mods first)

> Hi everyone — I'm Marco, I built Strata Remote, an Android companion for a home Strata server (streaming, phone tool calls, QR pairing, no cloud/account). It's in closed beta and I'm looking for testers who already run Strata. Disclosure: app source is private during beta; hub/changelog/feedback: https://github.com/Mosky87/strata-remote-community

### Hacker News (Show HN) — only when publicly tryable without a form

> **Title:** Show HN: Strata Remote – chat with the LLM you run at home, from Android
>
> **Body:** Strata Remote is an Android app for talking to a Strata server over LAN or tunnel. It streams tokens, runs and shows tool calls, takes photo/file attachments and keeps history on-device. Setup is one `strata launch` command on the PC and an address (or QR) on the phone — no cloud anywhere in the path. Feedback hub and changelog: https://github.com/Mosky87/strata-remote-community

### Product Hunt — only at public Play launch

> **Tagline:** Your local AI, in your pocket
>
> **Description:** Strata Remote is the Android companion for local inference: chat with the model you serve at home, with streaming, tool calls, attachments and QR pairing. Your hardware, your model, no cloud.

## Italian one-pager

**Strata Remote: la tua AI locale, in tasca.** Applicazione Android (8.0+) per parlare con il modello che esegui a casa con Strata, via LAN o tunnel (Tailscale, Cloudflare): risposte in streaming con Stop vero, tool call eseguite sul telefono, allegati foto/file, accoppiamento QR, blocco biometrico per le sessioni con chiave API. Niente cloud, niente account, nessun modello ospitato: il tuo hardware, il tuo modello. Serve un proprio server Strata.

**Closed beta gratuita** con iscrizione tramite form (https://forms.gle/2grJfR9HQ9rFJqhQA); i tester vengono aggiunti manualmente entro 48 ore. Sorgente privata in questa fase; hub pubblico per feedback e changelog: https://github.com/Mosky87/strata-remote-community · Sito: https://turtlinbytes.com/strata-remote/ · Privacy: https://turtlinbytes.com/privacy/

## Where to go next

- Beta sign-up: https://forms.gle/2grJfR9HQ9rFJqhQA
- Feedback hub & issues: https://github.com/Mosky87/strata-remote-community
- Product page: https://turtlinbytes.com/strata-remote/
- Changelog: [CHANGELOG.md](CHANGELOG.md)
- Privacy policy: https://turtlinbytes.com/privacy/
