# 5. Voices and speech

A phone attendant lives or dies by its voice. The first version used Piper, which is quick and
clear but sounds like a sat-nav. The whole point of the attendant is that callers can just talk to
it the way they would to a person, and a voice that sounds like a person helps a lot with that.
Kokoro was the upgrade, with Piper kept as the fallback.

## Kokoro on the CPU

[Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) is an 82 M parameter text-to-speech model with
a natural, warm delivery. It runs here through **kokoro-onnx** on ONNX Runtime, on the CPU, with the
`af_heart` voice at speed 0.95.

The GPU is busy with Whisper, and the CPUs are shared with llama.cpp, so ONNX Runtime is told to be
polite: a fixed number of threads and no busy-spinning. Without that, speaking a sentence made the
next LLM reply noticeably slower.

```python
import onnxruntime as ort
from kokoro_onnx import Kokoro


def load_kokoro(model_path: str, voices_path: str, threads: int = 6) -> Kokoro:
    # A few threads and no busy-spinning, so speaking never starves llama.cpp on the same CPUs.
    opts = ort.SessionOptions()
    opts.intra_op_num_threads = threads
    opts.inter_op_num_threads = 1
    opts.add_session_config_entry("session.intra_op.allow_spinning", "0")
    opts.add_session_config_entry("session.inter_op.allow_spinning", "0")
    session = ort.InferenceSession(model_path, opts, providers=["CPUExecutionProvider"])
    return Kokoro.from_session(session, voices_path)
```

The model files (`kokoro-v1.0.onnx`, about 310 MB, and `voices-v1.0.bin`) are downloaded once by the
install script. The download is resumable and checks the exact file size before the file is moved
into place, because the download was interrupted more than once.

### Pronunciation: misaki

Kokoro's default path turns text into phonemes with eSpeak, which is serviceable but flat. Kokoro's
own grapheme-to-phoneme library, **misaki**, is much more natural: better stress, better handling
of numbers and abbreviations, and eSpeak only as a fallback for unknown words.

```python
from misaki import en, espeak

british = False  # True for en-gb voices
g2p = en.G2P(trf=False, british=british, fallback=espeak.EspeakFallback(british=british))
phonemes, _ = g2p("Hi there, you've reached the Example household.")
samples, rate = kokoro.create(phonemes, voice="af_heart", speed=0.95, is_phonemes=True)
```

### Custom pronunciations

Family names are where any voice falls over. misaki accepts inline phonemes in a markdown-like
`[word](/phonemes/)` form, so the engine keeps a small dictionary in its config and rewrites each
sentence before phonemising it:

```json
{
  "pronunciations": {
    "Siobhan": "ʃɪvˈɔːn",
    "Nguyen": "wˈɪn"
  }
}
```

```python
import re


def apply_pronunciations(text: str, pronunciations: dict[str, str]) -> str:
    for word, phonemes in pronunciations.items():
        text = re.sub(rf"\b{re.escape(word)}\b", f"[{word}](/{phonemes}/)", text, flags=re.I)
    return text
```

The quickest way to get the phonemes right is to try spellings through misaki in a Python shell
until it says the name the way the family does, then copy its output.

### Piper as the fallback

If Kokoro can't load (a missing file, an ONNX Runtime upgrade gone wrong), the engine logs a warning
and loads **Piper** with `en_GB-cori-medium` instead. A worse voice beats a silent phone.

## Shaping speech for an 8 kHz line

Kokoro produces 24 kHz audio; the phone line carries 8 kHz (300 Hz to 3.4 kHz in practice).
Simply resampling works, but a few extra steps make a clear difference on a real handset:

```python
import math

import numpy as np
from scipy.signal import butter, resample_poly, sosfiltfilt

RATE = 8000


def phone_shape(x: np.ndarray, rate: int, peak: float = 0.7, gap_ms: int = 160) -> bytes:
    """Fit synthesised speech to an 8 kHz phone line: no rumble, 8 kHz, even level, short pause after."""
    x = np.asarray(x, dtype=np.float64)
    if x.size > 64:
        # Only trim rumble: the resampler already removes everything above 4 kHz,
        # and a tighter band thins the voice.
        sos = butter(2, 100, btype="highpass", fs=rate, output="sos")
        x = sosfiltfilt(sos, x)
    g = math.gcd(rate, RATE)
    x = resample_poly(x, RATE // g, rate // g)
    top = float(np.max(np.abs(x))) if x.size else 0.0
    if top > 0:
        x = x / top * peak * 32767
    pcm = np.clip(x, -32768, 32767).astype("<i2").tobytes()
    return pcm + b"\0" * (RATE * gap_ms // 1000 * 2)
```

Why each step is there:

* **High-pass at 100 Hz.** Low-frequency energy can't get down the line anyway, but it still uses
  up headroom and makes the codec work harder. A gentle second-order filter, run forwards and
  backwards so it doesn't smear the phase.
* **Not a full 300 to 3400 Hz band-pass.** We tried it. It made the voice thin and tinny; the
  resampler's own anti-alias filter already removes everything above 4 kHz.
* **Normalise every sentence to the same peak (70 % of full scale).** Kokoro's level varies from
  sentence to sentence, and the analogue side of the SL2100 doesn't forgive a hot signal: too loud
  and it distorts, and it makes the echo worse.
* **A short gap after each sentence (160 ms).** It gives the caller a natural moment to jump in, and
  stops sentences running into each other when the next one is ready early.

Whisper hears the other direction: 8 kHz caller audio, resampled up to 16 kHz. Nothing can put back
what the phone line removed, which is one reason the large model is worth it.

## Keep fixed phrases pre-rendered

Every phrase the attendant says word for word is synthesised once at start-up and kept in a cache:
the greetings (including one per house phone: "Hi Alex! What can I do for you?"), "Putting you
through to Sam now.", "Sorry, I didn't quite catch that.", the fillers and the goodbyes.

That matters for two reasons:

* They play **instantly**: the greeting starts the moment the call connects.
* They **never compete with the LLM** for CPU. Synthesising the greeting while llama.cpp warms the
  prompt cache made both slower.

The service starts answering calls immediately and pre-renders in the background, so a restart
doesn't leave the phone unanswered for half a minute.

## Writing for the ear

The system prompt asks for one short sentence (two at most, under 20 words) of plain spoken
Australian English: contractions, "No worries", the caller's name once it's known, no lists, no
markdown, no emoji. A cleaning pass removes anything that slipped through (`*`, `#`, emoji, `<think>`
blocks) before it reaches the voice. Long replies don't just take longer to say; they take longer to
*start*, because the first sentence is longer.
