# 2. The SL2100 SIP trunk

The goal of this chapter: four SIP trunks (004 to 007) between the SL2100 and FreePBX, in their own
trunk group, so that

* the SL2100 can send calls to FreePBX (number 900 for the attendant from a house phone, 990 for
  forwarded outside calls), and
* FreePBX can ring any house phone by dialling its extension number as a DID.

Every program number here is listed again in the
[WebPro cheat sheet](appendix-webpro-cheat-sheet.md).

!!! warning "Back up first"
    Save the full system database from WebPro (or PCPro) before you change anything, and write down
    the current value of every item before you change it. Some of these changes need a system
    **Initialization** (a restart of the call processor), which drops every call in progress.

## Step 1: leave the VoIP addresses alone

The obvious plan was to move the built-in VoIP onto the house LAN: set 10-12-09 (SIP address) and
84-26-01 (RTP address) to addresses in `192.0.2.0/24`. **WebPro refused.** It would not save either
value, with no useful error. Whether that is a firmware rule for the built-in VoIP or a WebPro
quirk, the factory addresses stayed:

| Program | Item | Value |
|---|---|---|
| 10-12-09 | Built-in VoIP SIP address | `172.16.0.10` |
| 84-26-01 | Built-in VoIP RTP address | `172.16.0.20` |

So the fix went the other way: FreePBX got a **second network interface in `172.16.0.0/16`**, on the
same Proxmox bridge as the SL2100's LAN port. The SL2100 never has to route anything; FreePBX simply
lives on its VoIP network as well as the house LAN. That is covered in
[chapter 3](03-freepbx.md#a-second-nic-on-the-sl2100s-voip-network).

## Step 2: SIP trunks and the trunk group

1. Check that trunks **004 to 007** exist and are SIP trunks (they are the IP trunk licences).
2. Put them in their own **trunk group, 3**, with 14-05 (Trunk Group). The analogue lines stay in
   their usual group. Trunk group 3 is "the way to FreePBX" from now on.
3. Give the trunks a sensible name in 14-01-01 so they are easy to spot on a phone display
   (for example `AI`).

## Step 3: point the SIP trunks at FreePBX, and register

The SIP trunk server settings live in **10-29 (SIP Server Information Setup)** and the registration
itself in **10-36 (SIP Trunk Registration Information Setup)**. Point both at FreePBX's VoIP-side
address and port:

| Program | Item | Value |
|---|---|---|
| 10-29-01 / 02 | Default Proxy outbound / inbound | optional: on, with 10-29-03 / 04 = `172.16.0.30` / `5062` |
| 10-29-05 | Registrar Mode | 1 (Manual) |
| 10-29-06 / 07 | Registrar IP address / port | `172.16.0.30` / `5062` |
| 10-36-01 | Registration | 1 (enable) |
| 10-36-02 | User ID (register ID) | any name, for example `sl2100` |

The registrar rows are the ones that matter. FreePBX matches the SL2100 by its IP address, so no
authentication name or password is needed.

!!! important "No registration, no INVITEs"
    With registration off, the trunk looked fine in WebPro and FreePBX could even reach the SL2100,
    but **the SL2100 never sent a single INVITE**. A call from a desk phone to trunk group 3 just
    failed. It only started sending calls once registration in 10-29 was turned on and the system
    had been through **a second Initialization**. The first restart after the change was not
    enough. If calls aren't arriving, check `pjsip show contacts` on FreePBX: no contact for the
    SL2100 means it hasn't registered, and it won't call.

## Step 4: let FreePBX ring the house phones (DID)

FreePBX transfers a caller by sending an INVITE to the SL2100 for the extension number, for example
`sip:103@172.16.0.10`. The SL2100 has to turn that number into an extension.

1. **22-02 (Incoming Call Trunk Setup):** set trunks 004 to 007 to **DID**.
2. **22-11 (DID Translation Table):** add one entry per house phone, received digits to
   destination extension:

    | Received | Rings |
    |---|---|
    | 101 | 101 |
    | 102 | 102 |
    | ... | ... |
    | 108 | 108 |

3. If your system has more than one translation table (22-10 sets their sizes), check which table
   the SIP trunks use.

Anything not in the table is refused, which is what you want: FreePBX can ring house phones and
nothing else.

## Step 5: test from a desk phone with Trunk Specified Access

Before any of the clever forwarding, test the trunk by hand. **Trunk Specified Access** lets a desk
phone seize one particular trunk and dial out on it:

```text
#0 004 900
```

That is the Specified Trunk Access service code (`#0` on this system; it is 11-12-15, so check
yours), the trunk number (004), then the
number to send to FreePBX (900). FreePBX's `from-sl2100` context answers 900 with the attendant in
internal mode. If you hear the greeting, the trunk works both ways. Try each trunk, 004 to 007.

Then test the other direction: from a FreePBX test extension, dial something that FreePBX sends to
`PJSIP/103@nec-sl2100`. Phone 103 should ring.

## Step 6: send the extension number on internal calls

By default, a call from a desk phone arrives at FreePBX with the trunk's register ID as the caller
number, not the extension. For the attendant to greet people by name ("Hi Alex!") it needs the
extension.

* **21-19-01 (IP Trunk Calling Party Number for Extension):** for each extension, set its own number
  (101 = `101`, 102 = `102`, and so on).

The priority is 21-19 (per extension), then 21-17 (per trunk), then the register ID in 10-36. NEC's
manuals don't say which SIP header carries it. On this system it arrived in the **From display name**,
so the dialplan reads both the From header and P-Asserted-Identity
([chapter 3](03-freepbx.md#caller-id-from-the-sl2100)).

## Step 7: echo cancellation

There is no echo canceller anywhere on the SIP and Asterisk path. The echo comes from the 2-wire
hybrid on the analogue CO card, so it has to be cancelled (or at least not made worse) on the
SL2100. Check the built-in VoIP's echo canceller settings for SIP trunks (84-31 on systems with a
VOIPDB: canceller on, NLP on, 128 ms tail) and the analogue trunk gains. Whatever echo is left is
handled by the engine's barge-in gate ([chapter 4](04-the-engine.md#barge-in-and-echo)).

## What you have now

* Trunks 004 to 007 registered to FreePBX in trunk group 3.
* A desk phone can dial `#0 004 900` and talk to the attendant.
* FreePBX can ring any house phone.

Outside calls still ring the house phones as before. Sending them to the attendant is
[chapter 7](07-outside-calls.md).
