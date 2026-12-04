# Build plan from scratch

The current deliverable is a public-facing design package and an offline storyboard. The milestones below describe future implementation work. Each ends with an observable result that can be recorded or tested.

| Milestone | Build it in this order | Acceptance check |
| --- | --- | --- |
| 1. Event replay | Create a Python environment and define the event schema. Write a synthetic JSONL fixture containing a question, a duplicate event, a gift streak, and a pause. Implement a replay clock and text-only event log. | Two runs of the fixture yield identical event ordering. A repeated delivery appears once. |
| 2. Scheduling | Add priority, capacity, expiry, streak grouping, and a single playback worker. Inject a fake clock and playback callback so timing tests run instantly. | A three-update streak produces one acknowledgement. An expired chat produces zero speech requests. Two overlapping inputs never start parallel audio. |
| 3. Audible host | Add one speech provider, a stock or licensed voice, a local audio sink, and cancel support. Use typed input and a fixed reply first. | Record one line end to end. Pause halfway through, hear silence, and verify resume begins with fresh input. |
| 4. Character replies | Load a persona from a file. Connect one model, validate its structured response, and enforce length, timeout, and per-session call limits. | A new question produces a new spoken reply. An invalid action or a late provider response leaves the host in a known state. |
| 5. Avatar and OBS | Connect playback events to a browser avatar, captions, and one gift reaction. Create an OBS scene with an AI-host disclosure and capture the host audio once. | A local recording shows the mouth moving during speech, the gift triggering one wave, and clean audio without echo. |
| 6. TikTok input | Choose a supported connection method for the test account. Normalize real chat and gift fixtures, then add reconnect handling. Keep the replay adapter for repeatable tests. | One real comment reaches the same handler as a replayed comment. Reconnection does not replay a thank-you. Record exactly which live inputs were observed. |
| 7. Rehearsal and supervised LIVE | Run a 20-minute synthetic session with chat bursts, slow speech, provider failure, disconnect, pause, and resume. Review the host account's available LIVE access and broadcast method. Run a supervised session when available. | Save queue drops by reason, median and 95th-percentile time to first audio, actual provider cost, and operator observations. Verify stop silences the host. |
| 8. Release evidence | Record a short clip, publish measured results, document setup and known limits, and update the README's status feature by feature. | A reviewer can tell which events were replayed, which integrations were live, and what the operator controlled. |

## First implementation session

1. Create the runtime package in a new branch of your implementation repository.
2. Define chat and gift event records and a stable event identity.
3. Write a fixture with the same five situations shown in the storyboard.
4. Build a command that reads the fixture and prints event decisions using simulated time.
5. Test duplicate delivery and one expired chat before introducing any provider keys.

## Recording the eventual showcase

Open with an actual viewer question or a clearly labeled replay. Show one audible character reply, one completed gift reaction, and a pause during playback. Put the event log beside the avatar for a few seconds so a reviewer can trace input to output. Label the recording with the mode, date, and integrations actually used.

A local OBS recording, a supervised LIVE test, and a scripted storyboard establish different things. Keep each clearly named in the release evidence.
