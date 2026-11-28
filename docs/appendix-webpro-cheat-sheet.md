# Appendix: WebPro program cheat sheet

Every SL2100 program touched in this build, in program order. Values are the ones used here; check
the current value on your own system, and note it down, before changing anything. Defaults marked
"SV9100" come from the SV9100 programming manual, which uses the same program numbering, because
the scanned SL2100 manuals are hard to read. Regional defaults can differ.

| Program | Item | Value | Why |
|---|---|---|---|
| 10-12-09 | Built-in VoIP SIP address | `172.16.0.10` (factory, unchanged) | WebPro wouldn't move it; FreePBX joins this network instead |
| 10-29-05 | Registrar Mode | 1 (Manual) | The SL2100 only sends INVITEs once it is registered |
| 10-29-06 / 07 | Registrar IP address / port | `172.16.0.30` / `5062` | FreePBX's second NIC and its `nec-voip` transport |
| 10-29-01 to 04 | Default proxy in/out, address, port | optional, same address and port | Only if your trunk needs a proxy |
| 10-36-01 | SIP trunk registration | 1 (enable) | As above |
| 10-36-02 | Register user ID | e.g. `sl2100` | FreePBX matches by IP; the name only needs to be consistent |
| 11-04 | Virtual extension numbering | a free number, e.g. `229` | Destination for the analogue lines' DIL; never rings anything |
| 11-12-14 | Trunk Group Access service code | `704` (default) | Part of the forwarding destination `704 3 990` |
| 11-12-15 | Specified Trunk Access service code | `#0` here (`#9` SV9100) | Desk-phone testing: `#0 004 900` |
| 14-01-01 | Trunk name, 004 to 007 | e.g. `AI` | Easy to recognise on phone displays |
| 14-01-13 | Trunk-to-trunk transfer | 1 | Needed for off-premise forwarding |
| 14-01-24 | Trunk-to-Trunk Outgoing Caller ID Through, 004 to 007 | **1** | The outside caller's number reaches FreePBX (in the From display name) |
| 14-01-25 | Continued/discontinued trunk-to-trunk conversation | 0 | No DTMF code can end a forwarded call |
| 14-02-12 | Detect network disconnect signal (CPC), 001 to 003 | 1 | A real hang-up still clears the call |
| 14-02-18 | Busy Tone Detection on Talking, 001 to 003 | **0** | The attendant's echoed voice can look like busy tone and drop the call |
| 14-02-19 | Busy tone detection cycles | 4 to 6, only if 14-02-18 stays on | One cycle (default 1) is far too easy to trigger |
| 14-02-23 | Caller ID Receiving Method, 001 to 003 | **0** (wait for caller ID) | Immediate ring forwards before the number arrives |
| 14-05 | Trunk group, 004 to 007 | group **3** | "The way to FreePBX" |
| 15-01-01 | Extension name, virtual extension | e.g. `AI attendant` | Readable displays |
| 20-21-03 / 04 | Long conversation cutoff, incoming / outgoing | 0 (never) | No timer cuts a long call |
| 21-19-01 | IP trunk calling party number, per extension | the extension's own number | FreePBX sees `103`, not the register ID, so the attendant can greet Alex by name |
| 22-02-01 | Incoming call trunk type, 001 to 003 | **4 (DIL)**, in the night modes the attendant should answer | Send the analogue lines to the virtual extension |
| 22-02-01 | Incoming call trunk type, 004 to 007 | **3 (DID)** | FreePBX rings house phones by extension number |
| 22-07-01 | DIL destination, 001 to 003 | the virtual extension, `229` | |
| 22-11 | DID translation table | `101`→101 ... `108`→108 | Only house phones can be rung from FreePBX |
| 24-02-07 | Trunk-to-trunk release warning tone | 1800 s (default) or more | Check nobody has shortened it |
| 24-02-10 | Disconnect trunk-to-trunk | 0 | Never cut a forwarded call |
| 24-09-01 | Call Forwarding type, virtual extension | **3 (all calls)** | Every call to the virtual extension goes to the attendant |
| 24-09-02 | CO Call Forwarding destination | `7043990` (`704` + group `3` + `990`) | Trunk group 3, number 990 on FreePBX |
| 25-07-07 / 08 | Long conversation warning / disconnect time | 3600 s / 10 s (defaults) or more | Check nobody has shortened them |
| 84-26-01 | Built-in VoIP RTP address | `172.16.0.20` (factory, unchanged) | Matched in FreePBX's identify section |
| 84-31 | Echo canceller for SIP trunks (VOIPDB systems) | canceller on, NLP on, 128 ms tail | The analogue hybrid is the source of the echo |

## After changing 10-29 or 10-36

Run a system **Initialization** from WebPro, wait for the SL2100 to come back, and check
`pjsip show contacts` on FreePBX. If there's still no contact, initialise **once more**: on this
system registration only started after the second one.

## Rolling back

| To undo | Set |
|---|---|
| Outside calls to the attendant | 22-02-01 for 001 to 003 back to 0 (Normal) |
| The SIP trunk entirely | 10-36-01 = 0, 10-29-05 = 0, then Initialize |
