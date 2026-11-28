# 11. Lessons and next steps

## Lessons

### You probably don't need a VOIPDB

The SL2100's built-in VoIP, with 8 channels and 4 IP trunk licences, was enough for the whole
project. Check the licence summary before buying hardware.

### Go to the phone system's network rather than move it

Trying to move the built-in VoIP onto the LAN went nowhere. A second virtual NIC on FreePBX took
minutes. When a box won't change, change what's around it.

### Registration is not optional on the SL2100

Without 10-29 registration the SL2100 never sends an INVITE, and the trunk otherwise looks healthy.
After changing it, expect to need a second Initialization.

### Latency is a budget, not a setting

No single change made the attendant feel quick. Streaming, the warm prompt cache, thinking off,
short replies, pre-rendered phrases, fillers and polite CPU threads each took a slice off.
Measure the first-words time on every turn and watch it.

### The analogue line is the hard part

Most of the strange problems came from the 2-wire analogue side, not the AI:

* **Caller ID costs a ring.** Waiting for the caller ID before the forward adds a few seconds; not
  waiting loses the number.
* **The line echoes.** There is no echo canceller on the SIP path, so the engine has to tell the
  attendant's own echo from a caller talking over it. A fixed threshold never worked on every line;
  a per-call gate that learns the echo does.
* **Busy tone detection listens to the conversation.** With 14-02-18 on, the SL2100 can mistake the
  attendant's voice for busy tone and drop the call. Turn it off, keep CPC on.
* **Mobiles and desk phones sound completely different.** Mobile callers arrive much quieter.
  Levelling the caller's audio before Whisper and a per-call barge-in gate fixed both
  understanding and interrupting.

### 8 kHz changes how a voice should be made

A voice that sounds lovely through speakers can sound thin or harsh on a handset. Shaping the
speech for the line (high-pass only, the resampler's own low-pass, an even level, a short gap) was
worth more than trying another voice. A "proper" 300 to 3400 Hz telephone band-pass made it worse.

### Pre-render everything you can

Greetings, "putting you through", fillers and goodbyes are the same every time. Rendering them once
at start-up makes them instant and keeps the CPU free for the model.

### Never trust the model with an action

The model is good at conversation and bad at honesty about what it has done. Every action is
checked in code: transfers, messages, house control and even what it is allowed to say. The system
prompt sets the tone; code sets the rules.

### Run offline

Download the models once and run the service in Hugging Face offline mode. A phone attendant that
can't start because the internet is down defeats the point of running it locally.

### Fail to the old behaviour

If anything goes wrong (the engine is down, the LLM times out, the attendant gives up), the call
rings the house phones exactly as it did before the project. That made it safe to test on the real
line from the first day.

## Next steps

Ideas for later, roughly in order:

* **Echo cancellation upstream.** Try the SL2100's echo canceller settings for SIP trunks properly,
  and Speex `DENOISE(rx)` / `AGC(rx)` in the dialplan, A/B tested against Whisper. A neural VAD
  (Silero) with double-talk detection would make barge-in more reliable than an energy gate.
* **Day and night modes.** Use the SL2100's night service modes in 22-02, so phones ring as usual
  during the day and the attendant answers at night, switched from Home Assistant.
* **Calendar awareness.** Let the attendant know, without saying so to outside callers, that someone
  is in a meeting, so it offers a message straight away.
* **Better caller names.** Look up the caller ID in the household's contacts (privately) so known
  callers are greeted by name.
* **Voicemail to text in the morning.** A daily summary of messages and missed calls.
* **A second voice** for internal calls, so it's obvious when you're talking to the house.

## Thanks

To the authors and maintainers of Asterisk and FreePBX, faster-whisper and CTranslate2, llama.cpp,
the Qwen team, Kokoro, kokoro-onnx and misaki, Piper, webrtcvad and Home Assistant. None of this
would be possible on one home server without their work.
