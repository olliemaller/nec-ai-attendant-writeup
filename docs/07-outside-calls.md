# 7. Outside calls

By now a desk phone can reach the attendant through the SIP trunk. This chapter sends real calls
from the analogue exchange lines to it, with the caller's number intact.

## The trick: forward to a virtual extension

The SL2100 has no "send this analogue line to that SIP number" setting. What it does have is a set
of ordinary features that, chained together, do exactly that:

```mermaid
flowchart LR
    co[CO trunk 001-003<br/>22-02 = DIL] -->|22-07| v[Virtual extension<br/>11-04]
    v -->|"24-09 Call Forwarding<br/>All Calls"| tg["Trunk group 3<br/>(SIP trunks 004-007)"]
    tg -->|"INVITE 990<br/>From: caller number<br/>(14-01-24)"| pbx[FreePBX<br/>from-sl2100, 990]
```

1. **DIL.** Each analogue trunk rings one destination directly (Direct In Line) instead of the
   usual ring group.
2. **A virtual extension** is that destination. It has no phone; it exists only to be forwarded.
3. **Call Forwarding All Calls** on the virtual extension sends every call off-premise, to number
   **990** through **trunk group 3**.
4. **Trunk-to-trunk caller ID through** passes the outside caller's number on to the SIP trunk.

The SL2100 now has an outside call (CO trunk) connected to another trunk (SIP), a trunk-to-trunk
call. That works, but it brings the trunk-to-trunk timers and analogue release rules into play
(see below).

## Step by step

### 1. Create the virtual extension

In **11-04 (Virtual Extension Numbering)**, create a virtual extension number that isn't used for
anything else, for example `229`. Give it a name in 15-01 so it shows sensibly on displays
(`AI attendant`).

### 2. Point the analogue lines at it

| Program | Item | Value |
|---|---|---|
| 22-02-01 | Incoming call trunk type, trunks 001 to 003 | **4 = DIL** (for each night mode the attendant should answer in) |
| 22-07-01 | DIL destination, trunks 001 to 003 | the virtual extension, `229` |

22-02 has a value for each of the night service modes. Set DIL only in the modes in which the
attendant should answer, and leave the others at Normal, if you want the phones to ring as usual
during the day and the attendant to take over at night.

### 3. Forward the virtual extension

| Program | Item | Value |
|---|---|---|
| 24-09-01 | Call Forwarding type, extension 229 | **3 = Call Forwarding All Calls** |
| 24-09-02 | CO Call Forwarding destination | Trunk Group Access code + group 3 + `990`, for example `704` `3` `990` |

The destination is dialled like a person would dial it from a phone: the Trunk Group Access service
code (11-12-14, `704` here), the trunk group (3), then the number (990). Check the access code on
your own system first.

Off-premise forwarding has to be allowed for the virtual extension's Class of Service, and
14-01-13 (trunk-to-trunk transfer) has to be on for the trunks involved. Both were already set on
this system; if the forward doesn't happen, check them.

### 4. Pass the caller's number through

| Program | Item | Value |
|---|---|---|
| 14-01-24 | Trunk-to-Trunk Outgoing Caller ID Through, SIP trunks 004 to 007 | **1** |

With this on, the SL2100 puts the **original caller's number** on the forwarded SIP call, instead
of its own. On this system it arrives in the **From display name**:

```text
From: "0491570156" <sip:sl2100@172.16.0.10>;tag=...
```

The `sl2100-cid` subroutine in the dialplan ([chapter 3](03-freepbx.md#caller-id-from-the-sl2100))
copies a number-shaped display name into `CALLERID(num)`. A withheld number arrives without one, and
the attendant treats the caller as withheld.

### 5. Keep the caller ID wait

| Program | Item | Value |
|---|---|---|
| 14-02-23 | Caller ID Receiving Method, trunks 001 to 003 | **0 = wait for caller ID** |

"Immediate ring" would forward the call 2 to 4 s sooner, but before the caller ID has arrived, so
the attendant would never know who is calling. The ring delay is the price of the number.

## Stopping the SL2100 from dropping the call

The first outside calls dropped part way through, often about a second after the attendant
finished a sentence. Two SL2100 behaviours can end a trunk-to-trunk call; both were suspects.

### Busy tone detection on talking (14-02-18)

With **14-02-18 (Busy Tone Detection on Talking)** on, the SL2100 listens to a connected analogue
call and releases it when it hears something like busy tone. Dealers turn it on for lines that don't
send a clean disconnect signal.

The trouble is what it hears. Australian busy tone is about 425 Hz, roughly 375 ms on and 375 ms
off. A synthetic voice has plenty of energy near 400 Hz, its syllables come in a steady rhythm, and
the line hybrid echoes the attendant's own voice back into the CO receive path. The end of a phrase
followed by a pause can look like one on-off cycle, and with the detector's default of a single
cycle (14-02-19 = 1), that's enough.

| Program | Item | Value |
|---|---|---|
| 14-02-18 | Busy Tone Detection on Talking, trunks 001 to 003 | **0 (off)** |
| 14-02-12 | Detect network disconnect signal (CPC / open loop) | **1 (on)**, so a real hang-up still clears the call |

If you need busy tone detection on talking calls, leave it on but raise 14-02-19 to 4 to 6 cycles.

Make sure *something* still clears the call when the caller hangs up. Without CPC (or busy tone
detection), a caller who hangs up leaves the CO trunk, the SIP trunk and the attendant connected
until a timer gives up. The engine ends a silent call after two prompts, and `max_call_seconds`
ends every call eventually, but the line stays busy until then.

### Trunk-to-trunk timers

These release a trunk-to-trunk call after a set time. At their defaults none of them fires within a
minute, but it's worth checking that nobody has shortened them:

| Program | Item | Suggested |
|---|---|---|
| 24-02-07 | Trunk-to-trunk transfer release warning tone | default 1800 s, or longer |
| 24-02-10 | Disconnect trunk-to-trunk | **0** (never) |
| 25-07-07 / 08 | Long conversation warning tone / disconnect time | 3600 s / 10 s, or longer |
| 14-01-25 | Continued/discontinued trunk-to-trunk conversation | **0**, so no DTMF code can end the call |
| 20-21-03 / 04 | Long conversation cutoff, incoming / outgoing | **0** (never) |

### Rule out a missing ACK first

A call that drops at a steady 30 to 40 s is very often not the SL2100 at all, but a SIP ACK that
never arrived: Asterisk retransmits its 200 OK and gives up after 32 s (RFC 3261 Timer H). Run the
SIP trace from [chapter 3](03-freepbx.md#capturing-a-sip-trace) and look at **who sends the BYE**
([chapter 10](10-troubleshooting.md#outside-calls-drop-after-3040-seconds)).

## Transfers back to the house

When the attendant puts a caller through, FreePBX dials `PJSIP/103@nec-sl2100`. That's a second SIP
trunk call into the SL2100, which the DID table ([chapter 2](02-sl2100-sip-trunk.md#step-4-let-freepbx-ring-the-house-phones-did))
maps to extension 103. While it rings and once it's answered, the caller uses **two** of the four SIP
trunks: one into FreePBX and one back out. With four trunks, two outside callers can be talking to
the house through the attendant at the same time.

The house phone shows the call as coming from the SIP trunk. Home Assistant can announce who it is
([chapter 8](08-home-assistant.md)) before it is picked up.

## Rolling back

To send the analogue lines back to the house phones, set 22-02 for trunks 001 to 003 back to
**0 = Normal**. Nothing else needs undoing. Keep a note of this somewhere the rest of the household
can find it.
