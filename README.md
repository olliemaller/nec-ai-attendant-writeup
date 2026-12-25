<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/olliemaller/nec-ai-attendant-writeup/main/images/banner-dark.png">
    <img src="https://raw.githubusercontent.com/olliemaller/nec-ai-attendant-writeup/main/images/banner.png" alt="AI Phone Attendant" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/olliemaller/nec-ai-attendant-writeup/actions/workflows/pages.yml"><img src="https://img.shields.io/github/actions/workflow/status/olliemaller/nec-ai-attendant-writeup/pages.yml?branch=main&style=for-the-badge&label=pages&labelColor=000000" alt="Pages"></a>
  <a href="https://github.com/olliemaller/nec-ai-attendant-writeup/blob/main/LICENSE"><img src="https://img.shields.io/github/license/olliemaller/nec-ai-attendant-writeup?style=for-the-badge&label=licence&color=FFFFFF&labelColor=000000" alt="Licence"></a>
  <a href="https://olliemaller.github.io/nec-ai-attendant-writeup/"><img src="https://img.shields.io/badge/Read-the%20site-FFFFFF?style=for-the-badge&logo=materialformkdocs&logoColor=white&labelColor=000000" alt="Read the site"></a>
  <a href="https://maller.com.au/projects/ai-phone-attendant/"><img src="https://img.shields.io/badge/Read-the%20write--up-FFFFFF?style=for-the-badge&labelColor=000000" alt="Read the write-up"></a>
  <a href="https://maller.com.au/"><img src="https://img.shields.io/badge/Site-maller.com.au-FFFFFF?style=for-the-badge&labelColor=000000" alt="maller.com.au"></a>
</p>

<p align="center">
  <b>A fully local AI phone attendant for an NEC SL2100.</b><br>
  The story, and a step-by-step how-to. Speech recognition, the language model and the voice all run on one home server.
</p>

---

> **December 2026:** this describes the first build. The engine has grown since (voice ID, PINs, phone
> approvals, message alerts, quiet hours, caller notes, and working behind the AVA voice agent), and some
> defaults have changed. Its [README](https://github.com/olliemaller/nec-ai-attendant) is the current reference.

This is the story, and a step-by-step how-to, of putting a conversational AI receptionist on an
**NEC SL2100** small business phone system in a family home. Nothing leaves the house: speech
recognition, the language model and the voice all run on one home server.

When someone rings the home's landline, the attendant picks up, says hello, works out who the caller
wants, and puts them through to the right phone, or takes a message if nobody answers. Picked up from a
desk phone inside the house, it also works as a voice remote for the smart home ("is the back
air-conditioner still on?").

The write-up follows a real build. Names, numbers and addresses have been changed: the house is
"the Example household", the people are Alex, Sam and Jordan, phone numbers are in the
0491 570 xxx range set aside for fiction, and LAN addresses are from the 192.0.2.0/24 documentation
range. The 172.16.0.x addresses are the SL2100's own factory VoIP defaults and are real.

> **Read the site:** this repository builds with MkDocs Material and is published with GitHub Pages.
> Start at [the overview](docs/index.md) or jump into a chapter below.

## The pieces

| Repository | What it is |
|---|---|
| [olliemaller/nec-ai-attendant](https://github.com/olliemaller/nec-ai-attendant) | The engine: AudioSocket + FastAGI service, speech, LLM, safeguards, HTTP API |
| [olliemaller/nec-ai-attendant-dashboard](https://github.com/olliemaller/nec-ai-attendant-dashboard) | LAN web dashboard: calls, transcripts, messages, allow and block lists, settings |
| [olliemaller/ha-nec-pbx](https://github.com/olliemaller/ha-nec-pbx) | Home Assistant integration for the SL2100, with an optional AI attendant add-on |
| this repository | The write-up you are reading |

## Architecture

```mermaid
flowchart LR
    caller([Outside caller]) -- analogue CO line --> co[SL2100<br/>CO trunks 001-003]
    phones([House desk phones<br/>ext 101-108]) --- sl[SL2100 CPU<br/>built-in VoIP]
    co -- "DIL to virtual ext,<br/>CFA to trunk group 3, 990" --> sl
    sl -- "SIP trunks 004-007<br/>172.16.0.10 / .20" --> pbx[FreePBX / Asterisk 22<br/>2nd NIC 172.16.0.30:5062]
    pbx -- "FastAGI :4573<br/>start / result" --> eng
    pbx -- "AudioSocket :9092<br/>8 kHz slin" --> eng[Attendant engine]
    eng --> vad[webrtcvad]
    eng --> stt[faster-whisper<br/>large-v3-turbo<br/>Tesla P4, int8]
    eng --> llm[llama.cpp<br/>Qwen3-30B-A3B<br/>streaming tool calls]
    eng --> tts[Kokoro af_heart<br/>CPU, misaki<br/>Piper fallback]
    eng -- "conversation API<br/>(house phones or checked callers)" --> ha[Home Assistant]
    eng -- "nec_ai_attendant_call events" --> ha
    ha -- announce / notify --> people([Household])
    pbx -- "transfer: Dial PJSIP/10x@nec-sl2100" --> sl
```

A call from outside goes like this:

1. The exchange rings an analogue CO line on the SL2100.
2. The CO line is set to **DIL** (Direct In Line) to a **virtual extension**. That extension has
   **Call Forwarding All Calls** set to an outside number, **990**, on **trunk group 3**: the four SIP
   trunks that lead to FreePBX.
3. FreePBX gets a SIP INVITE for 990, with the outside caller's number in the From display name
   (14-01-24 passes it through). The dialplan answers, tells the engine about the call over FastAGI
   and hands the audio over with **AudioSocket**.
4. The engine listens, transcribes, thinks, speaks, and finally reports back (transfer to 10x,
   take a message, hang up, or fall back).
5. For a transfer, FreePBX dials `PJSIP/103@nec-sl2100`. The SL2100 maps that DID to extension 103 and
   the phone rings. If nobody answers in 25 s, the caller goes back to the attendant, which offers to
   take a message.
6. If the engine is down, FreePBX rings every house phone instead, so no call is ever lost.

## What you need

* An NEC SL2100 with a CPU that has the **built-in VoIP** feature. You do **not** need a VOIPDB
  daughterboard: the CPU has 8 VoIP channels and 4 IP trunk licences of its own. See
  [chapter 1](docs/01-hardware-and-licences.md).
* WebPro (or PCPro) access to the SL2100, with the installer password.
* A Linux box for FreePBX/Asterisk 22 (an LXC on Proxmox in this build).
* A GPU for speech recognition. A second-hand **NVIDIA Tesla P4** (8 GB, 75 W, passively cooled) runs
  Whisper large-v3-turbo in int8 comfortably.
* Enough RAM and CPU for a llama.cpp server with **Qwen3-30B-A3B** (a mixture-of-experts model with
  about 3 B active parameters, so it is quick even when partly on CPU). Any OpenAI-compatible server
  with tool calls will do.
* Optionally, Home Assistant for house control and announcements.

## Results

Everything below has been tested on real calls:

* Outside calls on the analogue lines are answered by the attendant, with the caller's number.
* Callers are put through to the right phone by name or room, and come back to the attendant if no one
  answers.
* Messages are taken in the caller's own words, saved, and announced through Home Assistant.
* House phones can dial 900 to talk to the attendant and control the house through Home Assistant.
* Callers can talk over the attendant to interrupt it, on both mobiles and landlines.
* If the engine is stopped, outside calls ring all the house phones as before.

What it took, and every mistake along the way, is in the chapters.

## Chapters

1. [Hardware and licences](docs/01-hardware-and-licences.md)
2. [The SL2100 SIP trunk](docs/02-sl2100-sip-trunk.md)
3. [FreePBX and the dialplan](docs/03-freepbx.md)
4. [The engine](docs/04-the-engine.md)
5. [Voices and speech](docs/05-voices-and-speech.md)
6. [Latency](docs/06-latency.md)
7. [Outside calls](docs/07-outside-calls.md)
8. [Home Assistant](docs/08-home-assistant.md)
9. [Safeguards and privacy](docs/09-safeguards-and-privacy.md)
10. [Troubleshooting](docs/10-troubleshooting.md)
11. [Lessons and next steps](docs/11-lessons-and-next-steps.md)

Appendix: [WebPro program cheat sheet](docs/appendix-webpro-cheat-sheet.md)

## Building the site locally

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements-docs.txt
mkdocs serve        # http://127.0.0.1:8000
mkdocs build --strict
```

The workflow in `.github/workflows/pages.yml` builds the site on every push to `main` and deploys it
to GitHub Pages. In the repository settings, set **Pages → Source** to **GitHub Actions** once.

## Licence

* The text and diagrams are licensed under [Creative Commons Attribution 4.0](LICENSE) (CC BY 4.0).
* The code snippets and configuration examples are licensed under the [MIT licence](LICENSE-CODE).

NEC, SL2100, WebPro and PCPro are trademarks of NEC Corporation. This project is not affiliated
with or endorsed by NEC. Program numbers and defaults vary between firmware versions and regions:
read the real values on your own system before you change anything.
