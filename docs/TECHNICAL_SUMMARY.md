# Jarvis: technical summary

A **100 % local** voice assistant on a Windows 11 PC, with a mobile web app for the whole household. The AI runs on the
PC (Whisper, Qwen/Gemma on Ollama, FLUX, TripoSR). The cloud (Claude Code) is used only when explicitly asked for.

> [← Back to the presentation](../README.md) · [Versión en español](RESUMEN_TECNICO.md). The source code is private.

## Figures (December 2026)

| | |
|---|---|
| Python (Jarvis + tools) | 82 files, ~12,300 lines |
| Java (Spring Boot, hexagonal) | 115 files, ~6,900 lines · 15 controllers · ~100 endpoints |
| Angular (TypeScript) | 36 files, ~5,600 lines · 12 screens |
| Tools the AI can use | 45 (`@herramienta` in `jarvis/herramientas/`) |
| AI-free shortcuts | 78 rules (regular expressions) |
| Tests | 129 Python + 53 Java + ~200 voice phrases in the test battery |
| Hardware | RTX 2070 Super (8 GB VRAM), 16 GB RAM |

## Stack

| Layer | Technology |
|---|---|
| Speech → text | faster-whisper large-v3-turbo (CUDA), with `hotwords` and VAD |
| Text → speech | Piper (es_ES davefx, via onnxruntime + phonemizer) · Kokoro-onnx as an alternative |
| Voiceprint | sherpa-onnx CAM++ (CPU), threshold calibrated with leave-one-out |
| Brain | Ollama: `qwen3:4b-instruct` (default), `gemma3:4b` (fallback), `gemma4:12b` (summaries and vision) |
| Images | FLUX.2 klein 4B (GGUF Q8) with stable-diffusion.cpp |
| 3D | TripoSR (MIT) in its own venv → GLB / STL / 3MF |
| Cloud (optional) | Claude Code CLI (`-p`, stream-json), on the subscription, no API key |
| Web | Spring Boot 4.2 (JDK 25), hexagonal architecture · Angular 22 |
| Data | JSON on disk (no database, the owner's choice), shared by Python and Java |
| Network | Tailscale (`tailscale serve`, HTTPS, identity via header) |
| Version control | Git + updating from the web app itself |

## Architecture

```
 voice ─► Jarvis (Python) ◄──── engine 127.0.0.1:8766 (per-start secret) ────► Web (Spring + Angular) :8765 ◄── phone
          │  hearing / speech / voiceprint                                        │  (Tailscale + key)
          │  intent router → shortcuts → LLM (JSON output with enum)              │
          │  task queue + GPU turns                                               │
          ▼                                                                       ▼
       Ollama, FLUX, TripoSR                    datos/*.json  ◄── shared lock per area ──►
```

- **Two independent processes.** Jarvis (AI and voice) and the web app run separately. The web app stays up when
  Jarvis closes (game mode) and can **start it again**. Jarvis runs a copy of the `.jar`, so the web app can be rebuilt
  while it is running.
- **Internal engine** (`codigo/web/movil.py`): an HTTP API bound to `127.0.0.1` only, protected by a new secret on every
  start. It is the web app's only door to the AI and voice.
- **Auto-wake:** user actions from the phone start Jarvis if it is off (waits up to 240 s). Status queries never do,
  and with a game running it answers 503 instead of closing the game.

### Python packages (`codigo/`)

| Package | Responsibility |
|---|---|
| `nucleo/` | `router.py` (pure function: text + context → intents), `intenciones.py` (regexes), `atajos.py`, `cerebro.py` (Ollama), `cerrojo.py`, `ajustes.py` (`config/jarvis.toml`) |
| `habla/` | listening (wake word, recording, mic), speaking (sentence-by-sentence synthesis), voiceprint, intonation |
| `guardia/` | security gate for actions, emergency stop, PIN console |
| `modos/` | Claude, image, 3D, vision, task queue, GPU turns, dish photo |
| `areas/` | gym, calendar, notes, fridge (receipts), PC system |
| `web/` | internal engine, Spring launcher, console mirror |

`jarvis.py` holds only the main loop and the `ACCIONES` table (intent name → function).

### Hexagonal Java (`movil-springboot/`)

- `dominio/`: models and pure calculations (e.g. `CalculosNevera`: stock is never stored, it is computed).
- `aplicacion/`: use cases (`GestionarNevera`, `ServicioCalendario`, `ServicioCasas`…) and ports.
- `infraestructura/`: REST controllers, disk adapters (`*EnDisco`), engine client, scheduled tasks, security filter.

## Features

### Voice

- **Wake by name** («Jarvis»): energy segmentation + Whisper with `hotwords` + fuzzy matching. openWakeWord was
  rejected (it scored 0.00 on the owner's voice), and so was `initial_prompt` (it hallucinated the phrase on silence).
- **Obeys only its owner:** voiceprint check on the wake phrase and on commands. Other voices are ignored and logged.
- **Question detection from intonation:** F0 by autocorrelation; adds «¿?» when Whisper didn't.
- **Latency:**
  - Sentence-by-sentence synthesis in a producer thread with a single `OutputStream`.
  - Cache of short phrases, pre-warmed at startup.
  - Filler sounds («Eeeh…») that play instantly while the LLM keeps generating (assistant prefill in Ollama).
  - `127.0.0.1` instead of `localhost`: every request was losing **2.0 s** on the IPv6 attempt.
  - Result: the first sound went from ~4 s to ~1 s.
- **Personality** configurable in Markdown (`jarvis/personalidad.md`), with trimming and corrections in code (length,
  "who is speaking", stage directions), because a 4B model doesn't follow prompt rules well.

### How it decides what to do

1. **Router** (`router.py`): depending on the mode (normal, Claude, project, image, phone…) it returns named intents.
   It is a pure function and is tested without starting anything. It was validated against the old loop on
   **118,272 cases** (phrases × modes) with 0 differences.
2. **Shortcuts** (78): clear commands that skip the AI (faster, and nothing gets invented).
3. **LLM with structured output:** Ollama `format` = a JSON Schema with an `enum` of tool names + «ninguna» (none).
   On the AI-only battery, correct answers went from **63/165 to 126/165**, with 0 invented actions.
4. **"Pretends to do it" detector** (`finge_accion`): if the model replies «Done» without calling anything, it is
   corrected.

### Tools (45)

- **PC:** open apps (allowlist), move/minimize/close windows per screen, rotate screens, volume (global and per app),
  switch the speaker, system analysis (CPU, GPU, disks, Bluetooth and its battery, USB).
- **Media:** YouTube in the normal Chrome (with Premium), Netflix in a separate Chrome; play/pause, skips and
  "go to minute" through the Windows media session (SMTC/WinRT); exact speed; tabs through UI Automation.
- **Search:** Google in a hidden Chrome (Playwright over CDP), summary with sources, "open the first one".
- **Utilities:** timers, reminders, time and date, weather (Open-Meteo), phone battery, jokes.
- **Agenda:** view and add calendar entries, search meetings.

### Modes

| Mode | What it does |
|---|---|
| **Claude** | Voice conversation with Claude Code: accumulated dictation sent with «mandar» (send), an editing window with autocomplete, memory across restarts (`--resume`), its own rules, model switching by voice, live tokens and plan usage |
| **Project** | Claude Code inside another project: **read-only** (`Read, Glob, Grep`, no web); it edits only after a «yes» from the verified voice, with a backup first and "undo" |
| **Image** | FLUX.2 klein: Qwen translates the description into English (protecting quoted text), several versions, portrait/landscape |
| **3D** | Photo → printable mesh (TripoSR) as GLB/STL/3MF, with a viewer on the phone |
| **Notes** | Record meetings from the phone → transcript → summary with `gemma4:12b` + a second pass that checks figures, names and dates against the transcript → participants, title and appointments into the calendar |
| **Vision** | "What's in this photo?" with Claude or with local `gemma4:12b` |
| **Game** | Closes Jarvis entirely, empties the GPU and opens Steam; the web app stays up |

### GPU management (8 GB)

- **`grafica.py`:** GPU turns. One large model at a time: it waits until Jarvis has been idle for a while, unloads
  Qwen, runs the job, and loads Qwen back.
- **Task queue** (`datos/cola.json`): each task has its own "wait" (5 min idle for background jobs, 20 s for
  image/3D). Tasks of the same type are grouped into **a single GPU turn** (e.g. generating 40 dish photos without
  reloading the model 40 times). The web app can enqueue and cancel tasks while Jarvis is off.

### Mobile web app (Spring + Angular)

| Screen | Features |
|---|---|
| Chat / Console | Talk to Jarvis in writing, watch its console live, Claude usage bar ("health" 5 h and "mana" weekly) |
| Gym | Daily view (kcal and macros vs the Mifflin target), log in natural language or with a **photo** ("is this your dish?"), history charts, dish catalog with recipe and photo, exercises with a muscle map |
| Fridge | Shopping receipt read by the local AI, computed stock (batches − what the whole household ate, oldest first), expiry dates with a daily alert, prices and spending, shopping list, "what can I cook" |
| Calendar | Each person's own calendar and one per household |
| Notes | Recordings, transcripts and summaries; folders and people (add/remove a person from all of them without deleting recordings) |
| Images / 3D | Create, view, download |
| Queue | Pending GPU tasks |
| PC | Shut down/restart (now or scheduled), start Jarvis, game mode |
| Users | Add family members, checkbox permissions, households |
| Update | See the new changes on GitHub and update with one button |

### Multi-user

- Each person logs in with **their own** Tailscale account and pairs their phone with a 6-digit code that Jarvis says
  out loud. The key is bound to that account.
- Checkbox permissions (gym, photos, calendar, fridge) enforced by an **allowlist** in the security filter.
- Shared data (catalog, fridge) and per-person data (profile, days, personal calendar).

## Security

- **Identity:** voice verified by voiceprint, or a phone with two keys (Tailscale account + Bearer key stored as
  sha256). 5 failed codes lock pairing for 15 min.
- **Action gate** (`guardia/seguridad.py`): each tool is free, needs confirmation (a spoken «yes»), or is dangerous
  (two random words). With no voiceprint enrolled it fails closed: conversation only.
- **Prompt injection:** whatever comes from websites or other AIs is marked as data (`<datos_no_fiables>`), cleaned and
  truncated; at most one tool per utterance; nothing read is ever executed. Tested with a simulated injection.
- **Hardened Claude Code:** `--strict-mcp-config`, minimal tools per mode (photos: none), no API key, calls-per-hour
  cap, forbidden paths (`.env`, keys, databases), with the denials verified.
- **Emergency stop** (Ctrl+Alt+Shift+P) and a PIN console (scrypt).
- **Network:** everything on `127.0.0.1`, exposed only through `tailscale serve`. Nothing runs as administrator.
- **Uploads:** images checked by magic bytes (not by extension), max 8 MB.
- **Updates:** read-only deploy key with GitHub's host key pinned; fast-forward only (`--ff-only`), tests before
  applying, and **automatic rollback** if anything fails.

## Concurrency: Python and Java on the same JSON files

- Atomic writes (temp file + replace): nobody ever reads a half-written file.
- **Cross-language lock** per area (`datos/cerrojos/<area>.lock`, locking the first byte): Python (`msvcrt`) and Java
  (`FileChannel.lock`) respect each other. Reentrant, released if the process dies, gives up after 15 s. Tested in
  both directions.
- Rule: never hold the lock while calling the AI, Whisper or the other process.
- Partial updates: each side changes only its own fields on top of what is on disk.

## Quality

- **Tests:** `unittest` (no new dependencies) + JUnit; run on every build and before every update.
- **Phrase battery:** every voice rule must have example phrases (otherwise the test fails). Known failures are listed
  in `CONOCIDOS`, and the test flags them once they are fixed.
- **Measured comparisons** before deciding: LLMs (gemma vs qwen, 30 phrases through the full pipeline), voices
  (Piper ~30× real time vs Kokoro 3.6×), latencies in `datos/latencias.csv`.
- **Phased refactoring** (0 → 5), each phase verified piece by piece and confirmed live before the next one.
- Every action is logged in `jarvis/acciones.log`.

## Hard problems solved

| Problem | Cause | Solution |
|---|---|---|
| Every reply took 2 s too long | `localhost` tried IPv6 first | `127.0.0.1` for every local service |
| Play/pause and skips failed "sometimes" | Playwright leaves an event loop on the main thread, so `asyncio.run()` failed silently | WinRT calls run on their own thread |
| Every other command failed in Chrome | Pressing Alt alone moved focus to Chrome's menu | Alt + an unassigned virtual key; focus the document via UI Automation |
| The model said "done" without doing anything | Small model | JSON output with an `enum` + a fake-action detector |
| Inaccurate skips while a video plays | Chrome gives SMTC a stale position | Pause → read position → seek → play; direct JS in Jarvis's own Chrome |
| ">" didn't raise the speed | On the Spanish keyboard it is on another key | Physical keys with scan codes |
| Whisper invented the wake phrase on silence | `initial_prompt` | Only `hotwords` + VAD |
| Python and Java overwrote each other's JSON | Concurrent read-modify-write | A shared file lock across languages |
| Badly generated dish photos (drinks, fruit) | Generic template + Spanish names | A hand-written prompt per dish and, for 39 of them, real photos from Wikimedia Commons (credits in `datos/gym/fotos_creditos.json`) |
