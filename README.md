# Cue — AI live host for TikTok

Cue is a concept for an animated host that can answer a viewer aloud, acknowledge a gift, and hand control back to a human operator. The design tackles a timing problem familiar to live creators: chat keeps moving while the host is still speaking.

**Project status:** design and interactive storyboard. You can step through five scripted scenes locally. The TikTok connection, model-generated replies, synthesized voice, and broadcast integration are planned.

Separately, a private Python skeleton exists with settings, an event format with priority and expiry rules, a setup check and 15 automated tests. It does not yet run a LIVE, and its timing values differ from the storyboard's demo settings.

![Five scenes from the simulated Cue host monitor showing a viewer question, a reply, a gift streak, an expired comment, and an operator pause](docs/preview.gif)

### Try the preview

Download the repository, open `index.html` in a browser, and choose **Next scene**. **Back** revisits the previous moment and **Replay** starts over. The preview runs offline with fictional viewers, preset dialogue, and silent captions.

### What the host will do

| Moment | Intended behavior |
| --- | --- |
| A viewer asks a question | Pick a recent comment, generate a short in-character answer, and speak it while the avatar animates. |
| A gift arrives during a reply | Finish the current line, combine updates from the same gift streak, and acknowledge it once. |
| A chat burst fills the queue | Skip expired messages and keep a bounded backlog so the host stays with the conversation. |
| The operator presses pause | Stop playback, discard pending turns, and keep the avatar quiet until the operator resumes. |

### A design choice worth testing

Suppose one gift arrives as three cumulative updates: one rose, two roses, three roses. Thanking the sender on every update would interrupt the conversation three times. Cue’s proposed adapter groups updates by streak, takes the final count, and sends one acknowledgement to the voice queue. The storyboard shows the intended result. The implementation plan specifies how to test duplicate and late events.

### Project documents

- [System design](docs/system-design.md) covers the event format, queue decisions, voice pipeline, avatar, operator controls, and failure handling.
- [Build plan and acceptance checks](docs/build-plan.md) starts from a fresh repository and works up to a supervised LIVE test.
