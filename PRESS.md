# Strata Remote — press & community kit

Everything a blog, channel or community post needs about **Strata Remote**, in one
page. Copy freely; credit is welcome, not required.

**One-liner:** *Your local AI, in your pocket.*

**What it is:** Strata Remote is the Android companion for
[Strata](https://github.com/Niko1221/Strata), the open-source local inference
engine. It turns the model you serve at home — Qwen4-35B, NemoChonk-Nano-95B and
friends — into a private chat app on your phone: streaming answers, tool calls,
photo and file attachments, all over your LAN or a tunnel (Tailscale,
Cloudflare). No cloud, no account, no token metering: your hardware, your model.

**Facts at a glance**

| | |
|---|---|
| Platform | Android 8.0+ (API 26), phone |
| Price | Free |
| Source | Private during beta; feedback hub public |
| Server | Any OpenAI-compatible endpoint; Strata-native |
| Languages | English, Italian, German, Spanish, French, Hindi, Japanese, Portuguese, Russian, Chinese |
| Privacy | Chat history on-device (capped, prunable); API keys sealed with AES256-GCM in the Android Keystore; biometric gate on key-protected sessions |
| Setup | `strata launch --family qwen --model q2_0 --access lan --yes --no-tui`, then type the address or scan a QR |

## Screenshots

| | |
|---|---|
| ![Connect screen](assets/screenshots/connect.png) | ![Chat with a tool call](assets/screenshots/chat-tool-call.png) |
| Connect: LAN address, QR pairing, served models with load state. | Chat: streamed answer, a `get_current_time` tool call, auto-generated title. |
| ![Settings drawer](assets/screenshots/settings-drawer.png) | ![Attachments menu](assets/screenshots/attachments.png) |
| Settings drawer: history (max 10, prunable), theme, language. | Attach a photo, a text file, or link a folder for context. |

## Feature list (for spec-happy readers)

- Streaming chat over the OpenAI-compatible API, with a Stop button mid-flight.
- Tool calls rendered inline (`🔧 name → result`), including multi-step rounds.
- Attachments: photo (vision models), text file inlined, folder linked as context.
- QR pairing: encode address + key once, scan once.
- Biometric gate (fingerprint / device PIN) for sessions that use an API key;
  keys stored sealed (AES256-GCM, Android Keystore).
- Auto-generated conversation titles, editable by hand; session timestamp tag.
- Markdown export of a conversation; history capped at 10 sessions with prune.
- Settings drawer: theme, 10 languages, history management.
- Session control: Connected/Disconnect states, auto-end after 15 min idle.
- Logs & report dialog for bug reports that actually contain information.

## Ready-to-post copy

### Hacker News (Show HN)

> **Title:** Show HN: Strata Remote – chat with the LLM you run at home, from Android
>
> **Body:** Strata Remote is an Android app for talking to a local model server
> (the Strata engine, OpenAI-compatible) over LAN or tunnel. It streams tokens,
> runs and shows tool calls, takes photo/file attachments for vision models, and
> keeps history on-device. Setup is one `strata launch` command on the PC and an
> address (or QR) on the phone — no cloud anywhere in the path. Feedback hub and
> changelog: https://github.com/Mosky87/strata-remote-community

### Reddit — r/LocalLLaMA

> **Title:** I built an Android remote for my home Strata server — streaming, tool calls, attachments, no cloud
>
> **Body:** If you serve models at home with Strata (or anything OpenAI-compatible),
> Strata Remote puts the whole thing in your pocket: token-by-token streaming, inline
> tool calls, photo/file attachments for vision models, QR pairing, on-device history.
> Works over LAN or Tailscale/Cloudflare tunnels. Beta feedback welcome:
> https://github.com/Mosky87/strata-remote-community

### Reddit — r/Android / r/SideProject

> **Title:** Strata Remote: a private Android chat app for the AI you run at home
>
> **Body:** No account, no cloud, no subscription: it talks to the model server on
> your own PC (Strata engine or any OpenAI-compatible endpoint), streams answers,
> shows tool calls, and seals your API key in the Android Keystore. Open beta,
> feedback hub here: https://github.com/Mosky87/strata-remote-community

### Product Hunt

> **Tagline:** Your local AI, in your pocket
>
> **Description:** Strata Remote is the Android companion for local inference: chat
> with the model you serve at home, with streaming, tool calls, attachments and QR
> pairing. Your hardware, your model, no cloud.

## Italian one-pager

**Strata Remote: la tua AI locale, in tasca.** Applicazione Android per parlare con
il modello che esegui a casa (motore Strata, API OpenAI-compatible) via LAN o
tunnel: risposte in streaming, tool call in linea, allegati foto/file, accoppiamento
QR. Nessuna coda, nessun account, nessuna cloud: il tuo hardware, il tuo modello.
Cronologia su dispositivo, chiavi sigillate nel Keystore Android, gate biometrico
per le sessioni protette da chiave. Beta aperta: feedback e changelog in
https://github.com/Mosky87/strata-remote-community

## Where to go next

- Feedback hub & issues: https://github.com/Mosky87/strata-remote-community
- Product page: https://turtlinbytes.com/strata-remote
- Changelog: [CHANGELOG.md](CHANGELOG.md)