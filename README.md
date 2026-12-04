# AI TikTok Streamer

**An animated AI host for TikTok LIVE** that will answer viewers aloud, thank them for gifts and hand control back to a human operator.

> **Project proposal.** This page shows how the finished product will look and work. The screens are concept designs with made-up data.

## The problem

Chat keeps moving while a host is still speaking. A host that answers everything in order falls further behind, and one that thanks every gift update keeps interrupting itself. The streamer is designed around that timing problem.

## How a stream works

1. A person starts the session, picks the character and keeps the controls: pause, mute and end. The host is labelled as AI.
2. Viewers chat and send gifts as on any LIVE.
3. The system decides what deserves the next turn.
4. The host says one short line, with captions and movement, then picks again.

# AI and automation

## From comment to spoken reply

```mermaid
flowchart LR
    A[Chat or gift] --> B[Duplicates removed]
    B --> C[Short priority queue]
    C --> D[Pick a fresh event]
    D --> E[AI writes a short reply and it is checked]
    E --> F[Voice, avatar and captions]
    O[Operator pause or stop] --> C
    O --> F
```

## Where AI is used, and where it is not

| Step | AI or fixed rules |
|---|---|
| Choosing which message gets the next turn | Fixed rules |
| Writing the reply | AI (a language model) |
| Checking the reply | Fixed limits on length and actions, plus screening |
| Speaking it | AI voice (text-to-speech) |
| Mouth movement and captions | Follow the audio as it plays |
| Pause and stop | The human operator |

Rules handle the timing and safety decisions so they behave the same way every time. The model only writes the words.

## What the AI does

- Stay in one character and reply to one chosen comment with a short spoken line.
- Choose a movement from a small list, such as idle, smile or wave.
- Use only a little recent context from the session.

## What the AI cannot do

- It cannot override the operator. Pause silences the host, clears captions and waiting turns, and needs a manual resume.
- It cannot take instructions from viewers. Their text is treated as conversation only.
- It cannot invent its own actions outside the allowed list.

## What is automated

| Task | How it works |
|---|---|
| Duplicate events | The same message or gift delivered twice counts once |
| Gift streaks | Updates are grouped and thanked once, with the final count |
| Priority | A finished gift goes before ordinary chat, with a cap so chat still gets turns |
| Old comments | Checked before writing the reply and again before speaking it |
| Chat bursts | The queue has a limit, so the host does not fall behind |
| Spending | Paid AI calls stop at a set limit |

## When something fails

| Problem | What happens |
|---|---|
| TikTok disconnects | The operator sees it and the system retries, waiting longer each time |
| The model is too slow | The reply is skipped |
| Voice or audio breaks | The avatar returns to idle and the operator sees the error |

# On air, moment by moment

## 1. A viewer asks a question

![A viewer's drawing question waits in the queue while the host listens](screenshots/1-question.png)

The comment is accepted with its arrival time and an expiry.

## 2. The host takes one turn

![The host speaks one reply while a second viewer waits](screenshots/2-reply.png)

One line plays at a time. Another comment can queue while the host is speaking.

## 3. One gift streak, one thanks

![Three rose updates become a single thank-you](screenshots/3-gift.png)

One rose, two, then three arrive as updates. The host thanks the sender once, waves, and takes the gift before ordinary chat.

## 4. An old comment expires

![A comment waiting nineteen seconds is dropped](screenshots/4-expired.png)

Answering 19 seconds late would interrupt the next conversation, so the comment is dropped.

## 5. The operator pauses

![The host is paused and schedules no reply](screenshots/5-pause.png)

The person running the stream can stop the host at any moment.

# The operator's screens

## Set up a stream

![Setup screen with character, reply types, timing and limits](screenshots/setup.png)

The operator picks the character and voice, chooses what the host answers and sets timing and spending limits.

## Live control room

![Control room with the queue, current line, connections and pause button](screenshots/control.png)

During the stream the operator sees what is next, what is being said and what was skipped, and can pause, mute or end at any moment.

# The plan

| Stage | What gets built | How we check it |
|---|---|---|
| 1. Replay | Queue, priority and expiry rules, run on recorded events | Automated tests for duplicates, gift streaks and old comments |
| 2. Voice and avatar | AI replies, speech, captions and movement | Local rehearsals: timing, reply screening, pause |
| 3. LIVE connection | TikTok events and OBS broadcast | Disconnects, slow responses and spending limit |
| 4. Supervised LIVE | A short stream with an operator watching | Operator can stop it instantly; review what was skipped |
