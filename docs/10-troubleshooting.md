# 10. Troubleshooting

Nearly every problem below came up during the build; a few are the next things to check when the
obvious fix doesn't work. Each one has the symptom, the cause and the fix.

Three tools find almost everything:

* `asterisk -rx 'pjsip show contacts'` and `asterisk -rx 'pjsip show endpoint nec-sl2100'` on
  FreePBX: is the SL2100 registered and reachable?
* The SIP trace script ([chapter 3](03-freepbx.md#capturing-a-sip-trace)): who sent what, and who
  hung up.
* `journalctl -u nec-ai-attendant -f` on the engine: every caller line, reply, tool call, refusal
  and timing.

## The SL2100

### WebPro won't save a new VoIP address

**Seen:** changing 10-12-09 (built-in VoIP SIP address) or 84-26-01 (RTP address) to a LAN address
didn't stick.
**Fix:** leave them at `172.16.0.10` and `172.16.0.20` and give FreePBX a second NIC in
`172.16.0.0/16` on the same bridge ([chapter 3](03-freepbx.md#a-second-nic-on-the-sl2100s-voip-network)).

### The SL2100 never sends an INVITE

**Seen:** the trunks looked fine, FreePBX could qualify the SL2100, but a call from a desk phone to
trunk group 3 (or `#0 004 900`) failed, and FreePBX saw nothing.
**Why:** the SL2100 only sends calls on its SIP trunks once it is registered.
**Fix:** turn on registration in 10-29 (Registrar Mode, address and port) and 10-36-01, then put the
system through a **second Initialization**. The first restart after the change wasn't enough.
`pjsip show contacts` on FreePBX should then list `nec-sl2100/sip:...`.

### FreePBX dials a house phone and gets "not found" or a busy signal

**Why:** the number isn't in the DID translation table, or the trunks aren't set to DID.
**Fix:** 22-02 = 3 (DID) on trunks 004 to 007, and an entry in 22-11 for every extension FreePBX
may ring (101 to 108).

### Internal calls arrive with the register ID instead of the extension

**Seen:** the attendant didn't greet house phones by name; the log showed the caller as `sl2100`.
**Fix:** set 21-19-01 for each extension to its own number. The priority is 21-19, then 21-17, then
the register ID.

### Outside calls arrive with no caller number

**Why and fix, one of:**

* 14-01-24 (Trunk-to-Trunk Outgoing Caller ID Through) is off on the SIP trunks: set it to 1.
* 14-02-23 is "immediate ring", so the forward happens before the caller ID arrives: set it to 0
  (wait for caller ID).
* The number is there but in an unexpected header: the dialplan's `Log(NOTICE, ...)` line shows the
  From, PAI and RPID headers for every call from the SL2100. On this system it was the **From
  display name**.

### Outside calls ring for a long time before the attendant answers

**Why:** with 14-02-23 = 0 the SL2100 waits for the caller ID before presenting the call, which costs
about one ring cycle.
**Fix:** none, if you want the number. Immediate ring saves 2 to 4 s but loses the caller ID.

### Outside calls drop after 30–40 seconds

**First, find out who hangs up.** Run the SIP trace and make a call:

* **Asterisk sends the BYE**, often with "retransmission timeout" or "no reply to critical packet"
  in the log: the 200 OK was never acknowledged, and RFC 3261 Timer H (32 s) ended the call. Ringing
  time plus 32 s adds up to about 40 s. Check the Contact header the SL2100 sends, the transport
  (`nec-voip` on 5062), `rewrite_contact`, and that the identify section matches both `.10` and `.20`.
* **The SL2100 sends the BYE** while audio is fine: it's the SL2100 releasing the analogue side.
  The prime suspect is **14-02-18 (Busy Tone Detection on Talking)**: the attendant's voice, echoed
  back by the line hybrid, can look like 425 Hz busy tone to the detector. A drop about a second
  after the attendant finished a sentence is the classic pattern. Set 14-02-18 to 0 on the
  analogue trunks and keep 14-02-12 (CPC detection) on. Then check that no trunk-to-trunk timer has
  been shortened (24-02-07/10, 25-07-07/08, 20-21).

See [chapter 7](07-outside-calls.md#stopping-the-sl2100-from-dropping-the-call) for the full list.

### The caller hangs up but the line stays busy

**Why:** nothing tells the SL2100 the caller has gone: no CPC from the exchange, and busy tone
detection turned off.
**Fix:** keep 14-02-12 on. The engine also ends a silent call after two prompts, and every call
after `max_call_seconds`.

## FreePBX and Asterisk

### The new transport doesn't appear

**Seen:** `pjsip show transports` had no `nec-voip` after `module reload res_pjsip.so`.
**Fix:** new PJSIP transports only bind on a **full restart** (`fwconsole restart`).

### Port 5062, not 5060

**Seen:** a second transport on port 5060 can't bind.
**Why:** FreePBX's own transport is bound to `0.0.0.0:5060`, which already covers every address.
**Fix:** use another port (5062) and point the SL2100 at it.

### No audio, or audio one way only

**Why:** Asterisk advertised its LAN address in the SDP, which the SL2100's VoIP network can't
reach.
**Fix:** `media_address=172.16.0.30` on the `nec-sl2100` endpoint, plus `direct_media=no` and
`rtp_symmetric=yes`.

### Requests from the SL2100 are rejected as anonymous

**Why:** the SL2100 sent from `172.16.0.20`, which the identify section didn't match.
**Fix:** `match=172.16.0.10` and `match=172.16.0.20`.

### Stale contacts after the SL2100 restarts

**Fix:** `max_contacts=1` and `remove_existing=yes` on the AOR, and no static `contact=` line.

### AudioSocket rejects the call: the UUID lost its dashes

**Seen:** the engine never got a connection; Asterisk logged that the AudioSocket UUID was invalid,
and the call hung up straight after the `start` FastAGI call.
**Why:** an early version of the dialplan "cleaned" the UUID with `FILTER(0-9a-f,...)` to be safe.
`FILTER` keeps only the listed characters, so it **stripped the dashes**, and AudioSocket only
accepts a UUID in its normal 8-4-4-4-12 form.
**Fix:** take the UUID as it is, and only cut off the trailing newline:

```ini
same => n,Set(ATT_UUID=${SHELL(cat /proc/sys/kernel/random/uuid):0:36})
```

### "I'll ring the house for you" and then the call hangs up

**Why:** the dialplan handled `ATT_ACTION = transfer` but not `fallback`, so a fallback fell through
to `Hangup()`.
**Fix:** `GotoIf($["${ATT_ACTION}" = "fallback"]?down)` after the result call
([chapter 3](03-freepbx.md#the-attendant-dialplan)).

### After a missed transfer the attendant starts from scratch

**Why:** the note passed back to the engine didn't say which call it was.
**Fix:** set `ATT_NOTE=transfer_failed:${ATT_UUID}` *before* the next UUID is made, so the engine
can find the earlier conversation.

### The engine is down and outside calls go nowhere

**Fix:** that's what `ATT_READY` is for. If the `start` call can't reach the engine, `ATT_READY`
stays empty and the dialplan rings every house phone for 60 s.

## The engine

### Whisper falls back to the CPU, or fails to load on the GPU

**Seen:** `Whisper on cuda failed: ... libcublas ... not found` or `libcudnn ...`.
**Fix:** install `nvidia-cublas-cu12` and `nvidia-cudnn-cu12==9.*` into the virtual environment and
set `LD_LIBRARY_PATH` to their `lib` folders in the service's environment file (the install script
does this). The engine runs a tiny test decode at start-up, so a GPU that loads but can't run the
kernels is caught there and not on the first call. On a Tesla P4 use `int8`; `float16` is slow on
Pascal.

### The service hangs at start when the internet is down

**Seen:** with no internet connection, the engine can be slow to start or fail to load its models.
**Why:** faster-whisper (through the Hugging Face hub library) checks for newer model files when it
loads a model by name.
**Fix:** download the models once, then run the service with `HF_HUB_OFFLINE=1` (and a fixed
`HF_HOME`) so it only uses the local copies.

### Kokoro doesn't load

**Why:** a half-downloaded `kokoro-v1.0.onnx`. The model is over 300 MB and the download was
interrupted more than once.
**Fix:** delete the file and run the install script again. It now moves each file into place only once the
download has finished. If Kokoro still fails, the engine falls back to Piper and logs why.

### Replies take seconds to start, then come all at once

**Why:** Qwen3 was thinking before every answer.
**Fix:** `chat_template_kwargs: {"enable_thinking": false}`.

### The attendant reads out `<tool_call>` or JSON

**Why:** the model wrote its tool call as text in the content.
**Fix:** only the visible text is spoken, and `<tool_call>` blocks in the content are parsed as tool
calls ([chapter 4](04-the-engine.md#streaming-sentences-and-tool-calls)).

### "I'll put you through now"... and nothing happens

**Why:** the model said it but didn't call `transfer_call`.
**Fix:** the promise guard asks it, once, to actually call the tool.

### A message the caller never left

**Why:** the model "helpfully" filled in a message, a name or a number.
**Fix:** `take_message` checks that the name and most of the message's words were said on the call,
and that the callback number was said or matches the caller ID.

### The attendant keeps retrying a refused tool and never speaks

**Fix:** after a round where every tool failed, the next request uses `tool_choice: "none"`.

### The attendant interrupts itself

**Seen:** on some lines the attendant stopped mid-sentence for no reason.
**Why:** the line echo of its own voice was loud enough to pass the barge-in gate.
**Fix:** the gate learns this call's echo level (2.5 times the median level heard while talking),
real speech must last 500 ms, and the 350 ms after each reply is discarded
([chapter 4](04-the-engine.md#barge-in-and-echo)).

### Callers on mobiles can't interrupt, or aren't understood

**Why:** mobile calls arrive over the analogue line much quieter than desk phones.
**Fix:** a per-call gate instead of a fixed one, and quiet utterances are lifted (up to 8 times)
before Whisper hears them.

### Whisper mishears words spoken over the attendant

**Why:** the first barge-in code zeroed every frame under the gate, punching holes in the caller's
words.
**Fix:** only frames under half the gate are zeroed; the rest keep their real audio.

### "Thanks for watching"

**Why:** Whisper hallucinating on line noise.
**Fix:** known hallucinations are dropped, along with segments with a high no-speech probability
or a low average log probability.

### Whisper hears the names list in silence

**Why:** the names were passed as `initial_prompt`.
**Fix:** pass them as `hotwords`.

### Replies get slower after the attendant says a long sentence

**Why:** ONNX Runtime's spinning threads competed with llama.cpp for the CPUs.
**Fix:** fixed thread counts, spinning off ([chapter 5](05-voices-and-speech.md#kokoro-on-the-cpu)).

### Transfers take seconds longer when Home Assistant is slow

**Why:** the transfer waited for the Home Assistant event.
**Fix:** events are fired in the background, and the engine keeps a reference to each background
task so Python doesn't garbage-collect it half way through.

### The first reply is slow

**Fix:** warm llama.cpp's prompt cache during the greeting, and keep the system prompt identical
for the whole call ([chapter 6](06-latency.md#2-warm-the-prompt-cache-during-the-greeting)).

### One bad sentence ends the call

**Why:** an exception in speech synthesis (an odd character, for example) propagated up.
**Fix:** a failed sentence is logged and skipped; the call carries on.
