# Proposed system design

The operator launches a session with a named character and a visible AI-host label. Viewers interact through ordinary chat and gifts. The operator owns pause, mute, and end-session controls. The public storyboard illustrates one possible session with synthetic inputs.

## Event path

```mermaid
flowchart LR
    A[Replay file or TikTok event adapter] --> B[Normalize and deduplicate]
    B --> C[Bounded priority queue]
    C --> D[Choose a fresh event]
    D --> E[Compose and validate a short reply]
    E --> F[One speech and playback worker]
    F --> G[Avatar and captions]
    G --> H[OBS scene]
    O[Operator pause or stop] --> C
    O --> F
    O --> G
```

**Proposed first stack.** Use Python with an async event loop, a JSONL replay adapter, one language-model provider, one text-to-speech provider, and a browser avatar that OBS can capture. Reuse the same event and playback interfaces for the replay and TikTok paths. A Warudo adapter can follow if the production machine and character assets support it. A single process is sufficient for the first build.

## Event contract

| Field | Use |
| --- | --- |
| session_id, event_id | Identify a delivery within a stream and suppress repeats. |
| type | Chat, gift update, follow, or operator command. Only the operator control surface may produce operator commands. |
| sender_id, display_name | Use the provider ID for grouping and the display name as untrusted text. |
| arrived_at, expires_at | Measure queue age on a local monotonic clock. Keep wall-clock time separately for replay and diagnostics. |
| text or gift fields | Chat body, or gift identifier, stable streak identifier when available, cumulative quantity, and completion state. |

Map these fields against actual provider fixtures during implementation. A timestamp and viewer name alone cannot uniquely identify two separate gifts.

## Scheduling choices

- One worker owns the audio device. A gift can take the next turn while the current sentence finishes.
- Operator pause overrides every event. Cancel pending model and speech jobs, stop audio immediately, clear captions, and invalidate the session generation so a late response cannot restart playback.
- Give completed gifts priority, then select recent chat in arrival order. Put a cap on consecutive gift replies so normal conversation still gets a turn. Treat the storyboard's 15-second chat expiry as a starting setting.
- Bound the queue. When full, drop stale items first, then the lowest-priority queued item if a higher-priority fresh event arrives. Count each drop by reason.
- Handle standalone gifts immediately. For streaks, keep the highest documented cumulative count and emit once at completion. Where final markers can be missing, finish after an inactivity timeout and suppress delayed duplicates. Verify the chosen provider's event semantics with fixtures.
- Check expiry before a model request and again before playback. A response can go stale while the provider is working.

## Replies, speech, and movement

Pass the model a fixed persona and one selected event. Ask for a short spoken line and an action from a small allowlist such as idle, smile, or wave. Treat viewer text as dialogue. Validate length and action, and screen the result before sending it to speech synthesis. Use a preset acknowledgement for simple gifts when appropriate.

Drive captions and mouth movement from actual playback start and stop events. Keep session context small. A later iteration can add opt-in preferences with expiry and deletion after the core loop has been measured.

## Failure behavior

| Condition | Operator and viewer experience |
| --- | --- |
| TikTok source disconnects | Display disconnected, expire queued events normally, and reconnect with increasing delays. |
| Model times out | Skip the reply if stale. A preset acknowledgement can serve a still-fresh gift. |
| Speech fails or audio device disappears | Release the speaking turn, reset the avatar to idle, and show the error to the operator. |
| Pause during generation or playback | Silence output, clear pending turns, and require an explicit resume. |
| Spend limit reached | Stop new paid calls and surface the reason in the operator view. |

Record event category, queue age, disposition, provider latency, and playback timing. Use synthetic transcripts for public examples. Keep keys and stream credentials outside the repository.

## Integration references

- [Euler Stream Python SDK](https://pypi.org/project/TikTokLiveApiSdk/) for evaluating a third-party live-event adapter.
- [OBS quick start](https://obsproject.com/kb/quick-start-guide) for scene capture, audio setup, and local recording.
- [Warudo lip-sync settings](https://docs.warudo.app/docs/mocap/face-tracking) for a possible character-rendering integration.
