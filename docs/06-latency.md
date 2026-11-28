# 6. Latency

On a phone call, silence is loud. People expect an answer to start within about a second of finishing
their sentence; at two seconds they say "Hello?"; at three they think the line has dropped. Every
part of the pipeline adds a slice, so the work is in the budget.

## The budget

The clock that matters runs from **the moment the caller stops talking** to **the first sound of the
reply**. Here is where the time goes, with the settings that control each part:

| Step | What sets it | Setting in this build |
|---|---|---|
| Deciding the caller has finished | VAD end-of-speech silence | `silence_end_ms` = 550 ms |
| Speech to text | Whisper model, beam size, GPU | large-v3-turbo, int8, beam 5, Tesla P4 |
| Prompt processing | prompt length and the prompt cache | static prompt first, cache warmed during the greeting |
| First sentence from the LLM | tokens per second, thinking off, short replies | Qwen3-30B-A3B, `enable_thinking: false` |
| Synthesising the first sentence | sentence length, CPU threads | Kokoro on 6 threads, sentence by sentence |
| Getting audio to the caller | AudioSocket, the SIP trunk, the SL2100 | 20 ms frames, real-time pacing |

The engine logs both numbers for every turn: how long speech recognition took, and when the first
words were played (`first words after … s`). Watch those rather than guessing; the dashboard shows
the averages per day.

## What made the biggest difference

### 1. Stream everything

The LLM reply is streamed, and each finished sentence goes to the voice straight away. While
sentence 1 plays, sentence 2 is being synthesised, and the model is still writing sentence 3.
The caller hears the start of the answer long before the model has finished it.

### 2. Warm the prompt cache during the greeting

The greeting is pre-rendered, so it starts at once and lasts two or three seconds. During those
seconds the engine sends the full system prompt for this call to llama.cpp with `max_tokens: 1`.
By the time the caller has said "Hi, is Sam there?", the whole prompt is already in llama.cpp's
cache and only the caller's few words have to be processed.

For that to work the prompt has to be **identical** on every turn of the call, which is why the
caller's details and the local time are fixed at the start of the call and placed at the end of the
prompt.

The first turn also waits (at most a second) for the warm-up to finish, rather than racing it for
the same llama.cpp slot.

### 3. Turn off thinking

Qwen3 "thinks" before answering unless told not to. On a phone that is seconds of dead air, and the
thinking tokens count against `max_tokens`, so a long think can leave no room for the answer.
`chat_template_kwargs: {"enable_thinking": false}` turns it off.

### 4. Cover the unavoidable waits

Some waits can't be avoided: a tool call's arguments take a while to generate, and Home Assistant
may take a second to answer. Instead of dead air:

* If nothing has been said **2 s** after the caller stopped (`filler_after`), the attendant says a
  short filler: "Sure, just a sec."
* As soon as a tool call starts streaming, a tool-specific acknowledgement plays:
  "Sure, one moment." for a message, "Let me check." for house control.
* Each only plays once per turn, and never if the reply has already started.

### 5. Pre-render fixed phrases

Greetings, "Putting you through to Alex now.", goodbyes and fillers are synthesised at start-up
([chapter 5](05-voices-and-speech.md#keep-fixed-phrases-pre-rendered)). The most common action
lines cost no synthesis time at all.

### 6. Short replies

"Answer in one short sentence" in the system prompt is a latency setting as much as a style one. The
first sentence is what the caller waits for; a 30-word first sentence takes much longer to
synthesise than an 8-word one.

### 7. Keep the CPUs for the LLM

Kokoro and llama.cpp share the CPUs. ONNX Runtime with spinning threads made every reply after a long
sentence slower. Fixed thread counts with spinning off fixed it
([chapter 5](05-voices-and-speech.md#kokoro-on-the-cpu)).

## Latency that isn't the engine's

Two delays come from the phone side, and the engine can't do anything about them:

* **Caller ID before the first ring.** On an Australian analogue line the caller ID is sent before
  the first ring, and the SL2100 is set to wait for it (14-02-23 = wait for caller ID) before it
  presents the call. That adds a ring cycle or so before the forward happens. Switching to
  "immediate ring" saves 2 to 4 s, but then the forwarded call reaches FreePBX before the number
  has arrived, and the attendant doesn't know who is calling. We kept the wait.
* **The forward itself.** DIL to the virtual extension and Call Forwarding to trunk group 3 happen
  inside the SL2100 and are quick, but the call still has to ring out over SIP and be answered by
  FreePBX before the greeting can start.

## What not to do

* **Don't shorten `silence_end_ms` below about 500 ms.** It looks like free latency, but people pause
  in the middle of sentences, and being cut off is worse than waiting.
* **Don't send the whole reply's audio to Asterisk in one go.** It plays fine, but barge-in can no
  longer stop it: the audio is already queued on the PBX.
* **Don't use the LLM for things a lookup can do.** Saying the greeting, "putting you through" and
  "goodbye" are fixed lines in code.
