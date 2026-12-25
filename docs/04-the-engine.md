# 4. The engine

The engine is one Python asyncio service,
[olliemaller/nec-ai-attendant](https://github.com/olliemaller/nec-ai-attendant). It listens on two TCP
ports for Asterisk:

| Port | Protocol | Used for |
|---|---|---|
| 4573 | FastAGI | `start` (a call is coming, here are its details) and `result` (what to do next) |
| 9092 | AudioSocket | the call's audio, both ways, 20 ms frames of 8 kHz 16-bit mono |
| 8099 | HTTP + WebSocket | the dashboard and Home Assistant: calls, transcripts, messages, settings |

This chapter walks through one call from the engine's side. The voice is
[chapter 5](05-voices-and-speech.md), timing is [chapter 6](06-latency.md) and the safety checks are
[chapter 9](09-safeguards-and-privacy.md).

## The AudioSocket protocol in one screen

AudioSocket is refreshingly simple. Every message is a 3-byte header (one byte of kind, two bytes of
big-endian length) and a payload:

| Kind | Meaning | Payload |
|---|---|---|
| `0x00` | hang up | none |
| `0x01` | UUID | 16 bytes, the UUID from the dialplan |
| `0x03` | DTMF | one ASCII digit |
| `0x10` | audio | 16-bit little-endian slin, 8 kHz mono |
| `0xff` | error | error code |

```python
import asyncio
import struct

KIND_HANGUP, KIND_UUID, KIND_DTMF, KIND_AUDIO, KIND_ERROR = 0x00, 0x01, 0x03, 0x10, 0xFF
RATE = 8000
FRAME_MS = 20
FRAME_BYTES = RATE * FRAME_MS // 1000 * 2  # 320 bytes of 16-bit mono


def pack(kind: int, payload: bytes = b"") -> bytes:
    return struct.pack(">BH", kind, len(payload)) + payload


async def read_frame(reader: asyncio.StreamReader) -> tuple[int, bytes]:
    kind, length = struct.unpack(">BH", await reader.readexactly(3))
    return kind, (await reader.readexactly(length) if length else b"")
```

The first frame on a new connection is always the UUID. The engine looks up the details it was given
by the `start` FastAGI call under that UUID, and the call begins.

## FastAGI: start and result

FastAGI is AGI over TCP: Asterisk sends `agi_*` header lines, then a blank line, and then the script
talks to Asterisk with commands such as `SET VARIABLE`. The engine only needs two "scripts":

* **`start`** with the UUID, caller number, allowlisted flag, note and mode. The engine stores a
  `CallInfo` and sets `ATT_READY=1`.
* **`result`** with the UUID. The engine pops the call and sets `ATT_ACTION`, `ATT_DIAL`,
  `ATT_TARGET` and `ATT_NAME`.

Both servers only accept connections from the PBX's address (`allowed_peers`), so nothing else on
the LAN can start a fake call or read a result.

## The shape of a call

```mermaid
sequenceDiagram
    participant A as Asterisk
    participant E as Engine
    participant W as Whisper (GPU)
    participant L as llama.cpp
    participant K as Kokoro
    A->>E: FastAGI start(uuid, number, mode)
    E-->>A: ATT_READY=1
    A->>E: AudioSocket connect, UUID frame
    E->>L: warm the prompt cache (max_tokens=1)
    E->>A: greeting (pre-rendered audio)
    loop each turn
        A->>E: caller audio, 20 ms frames
        E->>E: webrtcvad finds the end of the utterance
        E->>W: transcribe (8 kHz to 16 kHz)
        W-->>E: text
        E->>L: chat completion, streamed, with tools
        L-->>E: first sentence
        E->>K: synthesise sentence 1
        E->>A: play sentence 1 while sentence 2 is synthesised
        L-->>E: tool call (transfer_call / take_message / end_call / house_control)
    end
    E->>A: hang-up frame
    A->>E: FastAGI result(uuid)
    E-->>A: ATT_ACTION=transfer, ATT_DIAL=PJSIP/103@nec-sl2100
```

## Finding the end of an utterance

The caller's audio comes in as 20 ms frames. **webrtcvad** (aggressiveness 2) marks each frame as
speech or not. The segmenter starts an utterance after three speech frames in a row (keeping a
200 ms pre-roll so the first syllable isn't clipped), and ends it after **550 ms** of non-speech.
Anything with less than 400 ms of speech in it is a click or a breath and is dropped.

```python
import collections

import webrtcvad


class Segmenter:
    """Splits 20 ms frames into utterances with webrtcvad."""

    def __init__(self, aggressiveness: int, min_speech_ms: int, silence_end_ms: int, max_ms: int) -> None:
        self.vad = webrtcvad.Vad(aggressiveness)
        self.min_frames = max(1, min_speech_ms // FRAME_MS)
        self.end_frames = max(1, silence_end_ms // FRAME_MS)
        self.max_frames = max(self.end_frames + 1, max_ms // FRAME_MS)
        self.preroll: collections.deque[bytes] = collections.deque(maxlen=10)
        self.reset()

    def reset(self) -> None:
        self.active = False
        self.buf = bytearray()
        self.voiced = 0
        self.run = 0
        self.silence = 0
        self.frames = 0

    def feed(self, frame: bytes, allow: bool = True) -> bytes | None:
        """allow=False marks a frame as not speech (e.g. below the barge gate) but keeps its real audio."""
        speech = allow and self.vad.is_speech(frame, RATE)
        if not self.active:
            self.preroll.append(frame)
            self.run = self.run + 1 if speech else 0
            if self.run >= 3:
                self.active = True
                self.buf = bytearray(b"".join(self.preroll))
                self.preroll.clear()
                self.voiced = self.run
                self.frames = len(self.buf) // FRAME_BYTES
                self.silence = 0
            return None
        self.buf += frame
        self.frames += 1
        if speech:
            self.voiced += 1
            self.silence = 0
        else:
            self.silence += 1
        if self.silence >= self.end_frames or self.frames >= self.max_frames:
            done, enough = bytes(self.buf), self.voiced >= self.min_frames
            self.reset()
            return done if enough else None
        return None
```

550 ms is a compromise. Shorter, and people who pause mid-sentence ("Could I speak to... um...
Sam?") get cut off. Longer, and every reply feels slow.

## Speech to text

faster-whisper **large-v3-turbo** in int8 on the Tesla P4. Phone audio is 8 kHz; Whisper wants
16 kHz, so the utterance is resampled with `scipy.signal.resample_poly`. A few settings made a big
difference on real calls:

* **Quiet callers are lifted.** If the utterance peaks below half scale, it is amplified (at most
  8 times) before Whisper hears it. Mobiles arrive much quieter than desk phones.
* **Names go in `hotwords`, not `initial_prompt`.** The directory names bias Whisper's spelling.
  With `initial_prompt` Whisper sometimes "heard" the prompt itself in silence.
* **Low-confidence segments are dropped,** using `no_speech_prob > 0.6` or `avg_logprob < -1.0`. If
  someone clearly spoke but Whisper wasn't sure, the attendant says "Sorry, I didn't quite catch
  that" (at most twice in a row) instead of guessing.
* **Known hallucinations are ignored:** "thanks for watching", "subtitles by" and a lone "you" are
  what Whisper invents from line noise.
* **A tiny test decode at start-up** proves the CUDA kernels actually run on this GPU, not just
  that they load. If they don't, the engine falls back to CPU and says so in the log.

## The language model

Qwen3-30B-A3B on a llama.cpp server, called through the OpenAI-compatible
`/v1/chat/completions` endpoint with **streaming** and **tools**. Settings that matter:

* `chat_template_kwargs: {"enable_thinking": false}`. Qwen3 thinks by default, and thinking costs
  seconds and eats `max_tokens` before a single word is spoken.
* `temperature: 0.3`, `max_tokens: 256`, `cache_prompt: true`.
* The **system prompt is static first, per-call details last** (caller number, allowlist status,
  local time, fixed at the start of the call). llama.cpp reuses its prompt cache for everything up to
  the first difference, so most of the prompt is never re-processed.

### Tools

| Tool | Available | What it does |
|---|---|---|
| `transfer_call(extension, caller_name)` | always | puts the caller through to an extension in the directory |
| `take_message(for_person, caller_name, callback_number, message)` | always | saves a message |
| `end_call(reason)` | always | says goodbye and hangs up |
| `house_control(request)` | **house phones, or a caller who has passed the checks** | passes a request to Home Assistant ([chapter 8](08-home-assistant.md)) |

The tool is chosen by the model; whether it is **allowed** is decided in code. For example,
`transfer_call` from an unknown outside caller is refused until the caller has actually said a
name, whatever the model thinks.

### Streaming sentences and tool calls

The reply is streamed. Every time a full sentence has arrived, it goes to the speaker straight away,
while the model is still writing the rest. Tool calls are streamed too: as soon as a tool's name is
complete, the engine can play a short acknowledgement ("Sure, one moment.") while the arguments are
still being generated.

Qwen sometimes writes its tool call as text (`<tool_call>{...}</tool_call>`) in the content instead
of in the structured field, and sometimes starts a `<think>` block. Neither may ever be spoken, so
only the "visible" text is handed to the voice:

```python
import json
import re
from typing import Any


def visible_text(raw: str) -> str:
    """What may be spoken of a (possibly unfinished) reply: no thinking, no tool-call text, no half-written tag."""
    t = re.sub(r"<think>.*?</think>", "", raw, flags=re.S)
    t = re.sub(r"<think>.*\Z", "", t, flags=re.S)
    t = t.split("<tool_call>")[0]
    return re.sub(r"<[^>]*\Z", "", t)


def text_tool_calls(raw: str) -> list[dict[str, Any]]:
    """Qwen-style <tool_call>{...}</tool_call> left in the content when the server did not parse it."""
    calls = []
    for i, body in enumerate(re.findall(r"<tool_call>\s*(\{.*?\})\s*</tool_call>", raw, flags=re.S)):
        try:
            obj = json.loads(body)
        except json.JSONDecodeError:
            continue
        if isinstance(obj, dict) and obj.get("name"):
            args = obj.get("arguments", {})
            calls.append({"id": f"text{i}", "type": "function", "function": {
                "name": str(obj["name"]), "arguments": args if isinstance(args, str) else json.dumps(args)}})
    return calls
```

### Guards against an over-helpful model

A language model on the phone has two bad habits: it **says** it has done things it hasn't, and it
**invents** details. Each has a guard in code.

**Promising without acting.** If the reply says "I'll put you through" (or "I've passed that on")
but contains no tool call, the engine doesn't speak it as the final answer. It adds a note from the
phone system ("you said you would do something but did not call the tool; call it now") and asks
again, once.

```python
PROMISE = re.compile(r"\b((put|get)(ting)? you through|transfer(ring)? you|connect(ing)? you)\b[^?]*$",
                     re.I | re.M)
MESSAGE_CLAIM = re.compile(
    r"\b(i'?ll|i will|i'?ve|i have)\s+(pass(ed)? (that|it|this|your message) on|let (him|her|them|\w+) know"
    r"|(left|saved|taken|noted|got|passed on) (your|the|that) message|make sure (he|she|they|\w+) gets?)"
    r"|\bmessage (is|has been|'s been) (saved|left|taken|passed on|sent)\b", re.I)
FAREWELL = re.compile(r"\b(good ?bye|bye( for now| now)?|thanks for calling|talk (to you )?soon|"
                      r"have a (good|great|nice|lovely) (day|night|evening|one|weekend))\b[^?]*$", re.I)
```

A goodbye without `end_call` ends the call too: the caller will hang up after "Bye for now", so
there's no point listening on.

**Inventing messages.** `take_message` is refused unless:

* the caller's name was actually heard on the call (at least one word of it), and isn't a
  placeholder such as "unknown" or "caller";
* at least 60 % of the message's real words (stop words aside) were said by the caller;
* the person it's for is in the directory (or "anyone");
* the callback number's digits were said on the call, or it matches the caller ID. Otherwise the
  caller ID is used and the model's number is kept, marked unverified.

```python
STOPWORDS = set("a an and are as at be but by for from have hi hello i i'm im is it it's its just let me "
                "my of on or please so that the this to us was we were with you your can could would "
                "like want wanted message leave tell him her them know".split())


def words_of(text: str) -> list[str]:
    return re.findall(r"[a-z0-9']+", text.lower().replace("’", "'").replace("‘", "'"))


def grounded(message: str, heard: list[str]) -> bool:
    """True when most of the message's real words were actually said by the caller (no invented messages)."""
    words = [w for w in words_of(message) if w not in STOPWORDS]
    if not words:
        return False
    said = set(words_of(" ".join(heard)))
    return sum(w in said for w in words) / len(words) >= 0.6
```

When a tool is refused, the reason goes back to the model as the tool result ("Not saved: ask the
caller for their name first"). After a round in which every tool failed, the next request is sent
with `tool_choice: "none"`, so the model has to **talk to the caller** rather than retry the tool
until the turn runs out.

Other small things that each fixed a real failure:

* Tool arguments that are cut off (`finish_reason: length`) or not valid JSON get a "call it again
  with complete, short arguments" result instead of crashing the turn.
* Tool calls and results stay in the call history, so later turns know what was really done and
  don't save the same message twice.
* A message said as the caller hangs up is still transcribed and saved: the engine flushes the
  utterance in progress and gives the model one last turn.
* If the LLM fails or times out (20 s), an outside caller hears "I'll ring the house for you now"
  and the dialplan falls back to ringing every phone.

## Barge-in and echo

Callers talk over the attendant, and they should be able to. The difficulty is that on an analogue
CO line, **the attendant hears itself**: the 2-wire hybrid on the CO card sends part of the outgoing
audio straight back, and there is no echo canceller on the SIP path.

The engine plays audio in real time, one 20 ms frame every 20 ms (never the whole sentence at once),
and checks the incoming audio after every frame:

1. **An energy gate.** While the attendant is talking, a frame only counts as the caller's speech if
   its RMS level is above the gate (`barge_rms`, 900 to start with).
2. **The gate learns the line's echo.** Most of what comes back while the attendant talks is its own
   echo, so after 25 frames the gate rises to `barge_echo_factor` (2.5) times the median level heard
   so far on this call. A quiet line keeps a low gate; a line with strong echo gets a high one.
3. **Half a second of real speech.** The caller has to keep talking above the gate for
   `barge_min_ms` (500 ms) before the attendant stops. A cough doesn't interrupt it.
4. **Keep the caller's real audio.** Frames under the gate are marked "not speech" for the VAD, but
   only frames under *half* the gate are zeroed. The first version zeroed every frame under the gate,
   which punched holes in the caller's words, and Whisper misheard them.
5. **Discard the echo tail.** After the last frame of a reply, the engine waits 350 ms
   (`echo_tail_ms`) with the gate still up before listening normally again.
6. **Speech queued while thinking is the caller.** Audio that arrived while the model was thinking
   (before the reply started playing) is taken ungated. It is kept for the next turn, but it only
   interrupts the reply if the caller carries on speaking over it.

When the caller does interrupt, the engine stops sending audio at once (the queue in Asterisk is
nearly empty because of the real-time pacing), and trims the call history to the sentences the
caller actually heard, so the model doesn't think it said things it didn't.

```python
import numpy as np


def drain_input(self, gate: int = 0) -> None:
    """Feed what has arrived to the segmenter. gate > 0 while we are talking."""
    while not self.frames.empty():
        frame = self.frames.get_nowait()
        if frame is None:
            raise Hangup
        allow = True
        if gate:
            rms = int(np.sqrt(np.mean(np.frombuffer(frame, dtype="<i2").astype(np.float32) ** 2)))
            self.echo_peak = max(self.echo_peak, rms)
            # Learn this call's echo level: most of what comes back while we talk is our own echo.
            self.echo_hist.append(rms)
            if len(self.echo_hist) >= 25:
                gate = max(gate, int(float(self.cfg.barge_echo_factor) * float(np.median(self.echo_hist))))
            self.gate_now = gate
            allow = rms >= gate
            # The gate decides what counts as speech, but quieter syllables keep their real audio.
            if rms < gate * float(self.cfg.get("barge_keep_ratio", 0.5)):
                frame = b"\0" * FRAME_BYTES
        utt = self.seg.feed(frame, allow)
        if utt:
            self.ready.append(utt)
```

## Silence, DTMF and limits

* No speech for 8 s: "Hello? Are you still there?". Twice: "I can't seem to hear anyone, so I'll
  hang up now."
* DTMF `0` goes to the operator extension, if one is configured.
* A call is ended politely after `max_call_seconds` (300 s) and after `max_turns`.

## Logs and the HTTP API

Every turn is logged with its timings (`stt … s`, `first words after … s`) and every call is
stored with its transcript, tool calls and outcome. The HTTP API on port 8099 (bearer token) serves
them to the [dashboard](https://github.com/olliemaller/nec-ai-attendant-dashboard) and pushes live
events over a WebSocket. The API is documented in the engine's `docs/API.md`.
