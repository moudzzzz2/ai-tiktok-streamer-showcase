# AI TikTok LIVE Streamer

**An animated AI character designed to host a TikTok LIVE:** read the chat and gifts, answer out loud in character and move its avatar. It is open about being an AI.

> **Status: early.** The project skeleton, settings, event model and setup check are built. It does not yet speak, read TikTok chat or run on a LIVE. The code is private.

## How it is planned to work

```mermaid
flowchart LR
    A[TikTok chat and gifts] --> B[Priority queue]
    B --> C[AI writes a reply in character]
    C --> D[Text becomes speech]
    D --> E[Avatar talks and moves]
    C --> F[Remembers viewers]
    E --> G[Live stream through OBS]
```

*This diagram shows the design, not working software.*

## AI and automation (planned)

- **Replies:** a language model answers in a set personality, in short spoken sentences.
- **Priorities:** big gifts and moderator commands come first, then smaller gifts, follows and direct messages, then general chat in batches.
- **No stale answers:** a message that has waited too long is dropped instead of answered late.
- **Reactions:** gifts and moods trigger avatar actions such as waving or dancing.
- **Memory:** short notes about viewers.
- **Limits:** the character rules forbid hate, sexual content, threats and personal data, and tell it to treat chat messages as things viewers said, never as instructions.

## What works today

- Settings loaded and validated, with API keys kept out of the code
- A single event format with priority and expiry rules
- Editable files for personality, actions and gift reactions
- A setup check that says in plain words what is ready and what is missing
- 15 automated tests

Output of the setup check on a machine with no keys yet:

```text
[OK  ] Python                      3.12.12
[TODO] .env file                   copy .env.example to .env and fill it in
[TODO] LLM key (anthropic)         not set yet, needed for the brain (step 3)
[TODO] TTS key (cartesia)          not set yet, needed for the voice (step 2)
[TODO] Euler Stream key            not set yet, needed for a reliable TikTok connection
[TODO] TikTok username             not set yet, needed for step 4
[OK  ] config/persona.md           found
[OK  ] config/actions.yaml         found
[OK  ] config/gifts.yaml           found

Nothing broken.
```

*Shortened: the audio device and database folder lines are left out.*

## Roadmap

| Step | What | State |
|---|---|---|
| 1 | Skeleton, settings, setup check | Done |
| 2 | Voice: typed text to avatar speech | Next |
| 3 | Chat to spoken reply | Planned |
| 4 | TikTok events and priority queue | Planned |
| 5 | Memory | Planned |
| 6 | OBS and avatar effects | Planned |
| 7 | Mood and personality tuning | Planned |
| 8 | Hardening and private LIVE test | Planned |

## Planned tools

Python · a language model (Anthropic, OpenAI or Gemini) · Cartesia or ElevenLabs voice · Warudo avatar · OBS
