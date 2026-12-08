# Jarvis: a local AI voice assistant

**Personal project · Python · Java (Spring Boot) · Angular · Local AI**

🇬🇧 English · [🇪🇸 Español](README.es.md) · [Technical summary](docs/TECHNICAL_SUMMARY.md)

> The source code is private. This repository only showcases the project.

A "Jarvis"-style voice assistant that runs entirely on my PC, without depending on the cloud, plus a web app so the
whole family can use it from their phones. I use it every day.

---

## In one sentence

I talk to my computer and it does things: plays music or shows, manages windows and screens, searches the web, logs
what I eat, takes meeting notes, creates images and 3D models… and it only obeys **my voice**.

## Demo

<!-- Videos: edit this file on github.com and drag each video here; GitHub turns it into a playable link. -->

*Videos coming soon.*

## What it does

- 🎙️ **Natural voice in Spanish:** it wakes when it hears its name, recognizes my voiceprint, and answers with its own
  personality in ~1 second.
- 🖥️ **Controls the PC:** apps, windows across 3 monitors, volume, speakers, YouTube and Netflix (pause, skip, speed,
  tabs).
- 🔎 **Searches the web** and summarizes with sources.
- 🤖 **Talks to Claude** when a more powerful AI is needed, and can review and change other code projects after I
  confirm by voice.
- 🎨 **Creates images and printable 3D models** with local AI.
- 📝 **Takes meeting notes:** records, transcribes, summarizes and puts appointments in the calendar.
- 🥗 **Diet and gym:** I log meals by voice or with a photo of the plate; it calculates calories and macros.
- 🧊 **Fridge:** reads the shopping receipt with AI, knows what's left, warns about expiry dates and suggests what to cook.
- 📱 **Web app for the whole household:** everyone has their own account, permissions and calendar.

## Technical challenges I solved

**1. Making a small AI reliable.**
The GPU has 8 GB, so the "brain" is a 4-billion-parameter model that often claimed to have done things it hadn't.
I solved it in layers:
- deterministic rules for clear commands;
- a pure, tested intent router;
- JSON output with a closed list of tools.

This **doubled the success rate (63 → 126 out of 165 phrases) with 0 invented actions**.

**2. Conversational latency.**
I measured every stage and attacked the bottlenecks:
- sentence-by-sentence speech synthesis in parallel, with a cache;
- filler sounds that play while the AI is thinking;
- a hidden network issue: `localhost` lost 2 s on every request by trying IPv6 first.

**Time to first sound went from ~4 s to ~1 s.**

**3. Several AIs on a single GPU.**
I built a turn manager and a task queue: it waits until the assistant is idle, unloads the conversation model, runs
the heavy job (images, 3D, summaries) grouping tasks of the same type, and loads the model back.

**4. Two languages on the same data.**
Python (AI and voice) and Java (web) read and write the same files. I designed a **cross-language file lock** with
atomic writes, tested in both directions.

**5. Security for an assistant that can act.**
- Voiceprint.
- Permission levels per action, with voice confirmation for sensitive ones.
- Protection against **prompt injection**: anything coming from websites or other AIs is treated as data, never as
  commands.
- Private network (Tailscale) with two keys for the phone.
- Emergency stop.
- Nothing runs as administrator.

**6. Refactoring without breaking anything.**
The main program grew to 2,700 lines. I split it in 6 phases. In the riskiest one, replacing the decision loop with a
router, I compared the old and new behaviour on **118,272 cases, with 0 differences**.

## Architecture

```
   Voice ─► Assistant (Python)  ◄──── secure internal API ────►  Web (Spring Boot + Angular)  ◄── Phone
            Whisper · Ollama · Piper                             Hexagonal architecture          (Tailscale)
            FLUX · TripoSR · Claude                              ~100 REST endpoints
```

- **Spring Boot web backend with hexagonal architecture** (domain, application and infrastructure kept apart).
- **Angular frontend**, designed for mobile.
- **AI in Python**, with local models: Whisper (speech to text), Qwen and Gemma (language and vision), Piper (text to
  speech), FLUX (images), TripoSR (3D).
- **Updates from the web app itself:** it pulls the changes from GitHub, runs the tests, and if anything fails it
  rolls back to the previous version on its own.

## By the numbers

| | |
|---|---|
| Code | ~25,000 lines (Python, Java, TypeScript) |
| Automated tests | 180+ plus a battery of ~200 voice phrases |
| REST endpoints | ~100 |
| Actions the AI can take | 45 |
| Local AI models | 6 |

## Technologies

`Python` `Java 25` `Spring Boot` `Angular` `TypeScript` `REST` `Hexagonal architecture` `Ollama` `LLMs`
`Whisper` `ONNX` `CUDA` `Prompt engineering` `Structured output (JSON Schema)` `Playwright` `WinRT / UI Automation`
`Git` `Tailscale` `Unit testing (unittest, JUnit)`

## What I learned

- **Measure before optimizing:** the big wins came from causes I didn't expect (IPv6, Chrome's focus).
- **Don't trust the model for what code can guarantee:** reliability comes from combining deterministic rules with
  AI, not from a longer prompt.
- **Security has to be designed in from the start** when a program can act on your behalf.
- **Refactor with a safety net:** automated tests and comparisons before touching anything.
