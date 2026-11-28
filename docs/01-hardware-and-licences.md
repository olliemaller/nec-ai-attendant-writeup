# 1. Hardware and licences

## The phone system

The Example household has run an NEC SL2100 for years: a 19-inch chassis with the CPU card, a few
digital and analogue extension cards, eight desk phones (extensions 101 to 108) and three analogue
exchange lines on a **3COIDB** card (CO trunks 001 to 003, with caller ID). The firmware in this
build is **05.21.03**.

The SL2100 talks SIP, but most guides assume a **VOIPDB** daughterboard, which this system does not
have. The surprise of the project was that it doesn't need one.

### Built-in VoIP: 8 channels and 4 IP trunks with no VOIPDB

The SL2100 CPU has a small VoIP engine of its own. Without a VOIPDB it gives you:

* **8 VoIP channels** (media resources for IP calls), and
* **4 IP trunk licences**, enough for four simultaneous SIP trunk calls.

Four trunks are plenty for a house: one call to the attendant, one transfer back, and two to spare.
In WebPro the four SIP trunks turn up as **trunks 004 to 007**, straight after the three analogue
lines.

The built-in VoIP has two fixed addresses on its own network, separate from the CPU's LAN address:

| What | Program | Factory value |
|---|---|---|
| SIP signalling address of the built-in VoIP | 10-12-09 | `172.16.0.10` |
| RTP (media) address | 84-26-01 | `172.16.0.20` |

Both live in `172.16.0.0/16`. Our first plan was to move them onto the house LAN. That failed (see
[chapter 2](02-sl2100-sip-trunk.md)), and the fix was to bring FreePBX to them instead.

!!! tip "Check your licences first"
    In WebPro, look at the licence summary before you start. If the system already shows
    IP trunk licences and you can see trunks after the last analogue port, you can follow this guide
    as it is. If not, you need an IP trunk licence from your NEC dealer, not a VOIPDB.

## The server

Everything else runs on one Proxmox host in the garage rack:

| Part | Used for |
|---|---|
| Two LXC containers | FreePBX (Asterisk 22) in one; the attendant engine and llama.cpp in the other |
| **NVIDIA Tesla P4**, 8 GB | faster-whisper large-v3-turbo in int8 (speech to text) |
| CPU cores | llama.cpp (Qwen3-30B-A3B), Kokoro text to speech |
| One bridge (`vmbr0`) | the house LAN, plus the SL2100's 172.16.0.0/16 VoIP network on the same wire |

The Tesla P4 is a good fit for a home server: it is cheap second-hand, draws 75 W from the slot (no
power cable), and is passively cooled, so it needs a fan blowing through it in a desktop case. It has
no display outputs and its Pascal architecture has no fast FP16, so run Whisper in **int8**
(`compute_type=int8`), which also halves its memory.

!!! note "GPU in an LXC"
    Pass the NVIDIA device nodes through to the container and install the matching driver userspace
    in it. faster-whisper (CTranslate2) also needs cuBLAS and cuDNN 9. The simplest way to get them is
    the `nvidia-cublas-cu12` and `nvidia-cudnn-cu12==9.*` pip wheels in the engine's virtual
    environment, with `LD_LIBRARY_PATH` pointed at their `lib` folders. The engine's install script
    does exactly that.

## The models

| Job | Model | Where it runs | Why |
|---|---|---|---|
| Voice activity | webrtcvad (aggressiveness 2) | CPU | Tiny and quick: 20 ms frames in, yes or no out |
| Speech to text | faster-whisper **large-v3-turbo**, int8 | Tesla P4 | Near large-v3 accuracy at a fraction of the decode time |
| Language model | **Qwen3-30B-A3B** on llama.cpp | CPU/GPU | Mixture of experts: about 3 B active parameters, so fast; good at tool calls |
| Voice | **Kokoro** v1.0 (`af_heart`) via kokoro-onnx | CPU | Natural, warm voice; fast enough on CPU |
| Fallback voice | **Piper** `en_GB-cori-medium` | CPU | If Kokoro fails to load, the service still speaks |

No cloud service is involved at call time. The models are downloaded once and the service is then
run with Hugging Face's offline mode, so a dropped internet connection can't stop it starting (see
[chapter 10](10-troubleshooting.md#the-service-hangs-at-start-when-the-internet-is-down)).

## The addresses used in this guide

| Device | Address |
|---|---|
| SL2100 CPU (WebPro) | `192.0.2.10` |
| SL2100 built-in VoIP, SIP | `172.16.0.10` (factory default) |
| SL2100 built-in VoIP, RTP | `172.16.0.20` (factory default) |
| FreePBX, house LAN | `192.0.2.20` |
| FreePBX, second NIC on the VoIP network | `172.16.0.30/16` |
| Attendant engine and llama.cpp | `192.0.2.30` |
| Home Assistant | `192.0.2.40` |

Replace them with your own.
