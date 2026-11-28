# 3. FreePBX and the dialplan

FreePBX (Asterisk 22) sits between the SL2100 and the engine. It does four jobs:

1. Terminates the four SIP trunks from the SL2100.
2. Answers 900 and 990 and connects the call to the engine with **FastAGI** and **AudioSocket**.
3. Carries out what the engine decides: dial a house phone, or hang up.
4. Rings every house phone if the engine is down.

All the Asterisk configuration goes in the `_custom.conf` files, which FreePBX leaves alone, between
`; ---- ... begin ----` and `; ---- ... end ----` markers so the scripts can be re-run safely. Each
script backs up the files it touches first.

The snippets below assume FreePBX runs in Proxmox container 130 and are run on the Proxmox host. If
FreePBX runs on its own machine, run the part between `<<'EOS'` and `EOS` on it directly.

## A second NIC on the SL2100's VoIP network

The SL2100's built-in VoIP sits at `172.16.0.10` (SIP) and `172.16.0.20` (RTP), and WebPro won't move
it ([chapter 2](02-sl2100-sip-trunk.md#step-1-leave-the-voip-addresses-alone)). So FreePBX gets a
second interface in `172.16.0.0/16` on the same bridge as the SL2100, and a PJSIP transport of its
own on that address.

The transport uses port **5062**, not 5060: FreePBX's own transports are already bound to 5060 on
all addresses, and a second UDP transport can't share the port.

```bash
#!/usr/bin/env bash
# Gives FreePBX (CT 130) a second address, 172.16.0.30/16, on the SL2100's built-in VoIP network
# (SL2100 SIP 172.16.0.10, RTP 172.16.0.20), with a PJSIP transport on port 5062 for the trunk.
# Run on the Proxmox host. Re-runnable. Backs up the PJSIP custom files first.
set -euo pipefail
CT=130
if ! grep -q '^net1:' /etc/pve/lxc/$CT.conf; then
  cp -a /etc/pve/lxc/$CT.conf /root/$CT.conf.bak-voipnet
  pct set $CT -net1 name=eth1,bridge=vmbr0,ip=172.16.0.30/16,type=veth
fi
sleep 3
pct exec $CT -- ip -4 addr show eth1
pct exec $CT -- bash -s <<'EOS'
set -euo pipefail
cd /etc/asterisk
stamp=$(date +%Y%m%d%H%M%S)
for f in pjsip.transports_custom.conf pjsip.endpoint_custom.conf pjsip.aor_custom.conf pjsip.identify_custom.conf; do
  touch "$f"; cp -a "$f" "$f.bak-voipnet-$stamp"
  sed -i '/; ---- nec-sl2100 begin ----/,/; ---- nec-sl2100 end ----/d' "$f"
done
cat >> pjsip.transports_custom.conf <<'EOF2'
; ---- nec-sl2100 begin ----
[nec-voip]
type=transport
protocol=udp
bind=172.16.0.30:5062
; ---- nec-sl2100 end ----
EOF2
cat >> pjsip.endpoint_custom.conf <<'EOF2'
; ---- nec-sl2100 begin ----
[nec-sl2100]
type=endpoint
transport=nec-voip
context=from-sl2100
disallow=all
allow=ulaw,alaw
aors=nec-sl2100
direct_media=no
media_address=172.16.0.30
rtp_symmetric=yes
force_rport=yes
rewrite_contact=no
dtmf_mode=rfc4733
send_pai=no
trust_id_inbound=yes
from_domain=172.16.0.30
; ---- nec-sl2100 end ----
EOF2
cat >> pjsip.aor_custom.conf <<'EOF2'
; ---- nec-sl2100 begin ----
[nec-sl2100]
type=aor
max_contacts=1
remove_existing=yes
qualify_frequency=60
; ---- nec-sl2100 end ----
EOF2
cat >> pjsip.identify_custom.conf <<'EOF2'
; ---- nec-sl2100 begin ----
[nec-sl2100]
type=identify
endpoint=nec-sl2100
match=172.16.0.10
match=172.16.0.20
; ---- nec-sl2100 end ----
EOF2
chown asterisk:asterisk pjsip.*_custom.conf
echo "== restarting Asterisk (a new transport needs a full restart, not a reload) =="
fwconsole restart >/dev/null 2>&1 || systemctl restart freepbx
sleep 12
asterisk -rx 'pjsip show transports'
echo "Waiting up to 2 minutes for the SL2100 to register..."
for i in $(seq 1 24); do
  asterisk -rx 'pjsip show contacts' | grep -q 'nec-sl2100/sip' && break
  sleep 5
done
asterisk -rx 'pjsip show contacts' | grep -E 'nec-sl2100|Objects' || true
EOS
```

Points worth knowing:

* **`media_address=172.16.0.30`**: without it, Asterisk put its LAN address in the SDP and the
  SL2100 sent the audio nowhere (one-way or no audio).
* **`match=172.16.0.20`** as well as `.10`: the SL2100 can send requests from either address, and
  an unmatched request is treated as an anonymous caller and rejected.
* **The AOR has no static `contact`.** An earlier version had `contact=sip:172.16.0.10:5060`; once
  registration was on, the SL2100's registered contact replaces it. `max_contacts=1` with
  `remove_existing=yes` stops stale contacts piling up after the SL2100 restarts.
* **`trust_id_inbound=yes`** lets Asterisk read the caller ID the SL2100 sends.
* **Restart, don't reload.** A new PJSIP transport only binds on a full restart.

## Caller ID from the SL2100

What arrives depends on the call:

| Call | Where the number is |
|---|---|
| House phone to 900 (with 21-19 set) | the extension number, in the From display name or user |
| Outside call forwarded to 990 (with 14-01-24 on) | the outside caller's number, in the **From display name** |

So the dialplan prefers P-Asserted-Identity when there is one, and otherwise uses the From display
name if it looks like a phone number. It logs all three headers, which is how we found out where the
number was.

## The attendant dialplan

```ini
; ---- nec-ai-attendant begin ----
[from-internal-custom]
; 900 from a FreePBX extension: the attendant in internal mode
exten => 900,1,Set(ATT_MODE=internal)
 same => n,Goto(nec-ai-attendant,s,1)

[from-sl2100]
; 900 from a house phone on the SL2100: internal mode (house control allowed)
exten => 900,1,Set(ATT_MODE=internal)
 same => n,Gosub(sl2100-cid,s,1)
 same => n,Goto(nec-ai-attendant,s,1)
; 990: outside calls forwarded by the SL2100
exten => 990,1,Set(ATT_MODE=outside)
 same => n,Gosub(sl2100-cid,s,1)
 same => n,Goto(nec-ai-attendant,s,1)
; anything else from the SL2100 is refused: FreePBX is not a way out to the world
exten => _X.,1,NoOp(SL2100 dialled ${EXTEN}: not allowed)
 same => n,Hangup(21)

[sl2100-cid]
exten => s,1,Set(ATT_PAI=${PJSIP_HEADER(read,P-Asserted-Identity)})
 same => n,Log(NOTICE,SL2100 caller: From=${PJSIP_HEADER(read,From)} PAI=${ATT_PAI} RPID=${PJSIP_HEADER(read,Remote-Party-ID)})
 same => n,ExecIf($["${ATT_PAI}" != ""]?Set(CALLERID(num)=${CUT(CUT(ATT_PAI,@,1),:,2)}))
 same => n,ExecIf($["${ATT_PAI}" = "" & ${REGEX("^[+]?[0-9]{3,15}$" ${CALLERID(name)})}]?Set(CALLERID(num)=${CALLERID(name)}))
 same => n,Log(NOTICE,SL2100 caller number used: ${CALLERID(num)})
 same => n,Return()

[nec-ai-attendant]
exten => s,1,NoOp(AI attendant for ${CALLERID(num)} mode ${ATT_MODE})
 same => n,Answer()
 same => n,Set(ATT_NOTE=)
 same => n,Set(ATT_LOOPS=0)
 same => n(start),Set(ATT_LOOPS=$[${ATT_LOOPS} + 1])
 same => n,GotoIf($[${ATT_LOOPS} > 3]?bye)
 ; AudioSocket needs a real UUID, dashes and all (see chapter 10)
 same => n,Set(ATT_UUID=${SHELL(cat /proc/sys/kernel/random/uuid):0:36})
 same => n,Set(ATT_ALLOW=${DB_EXISTS(allowlist/${CALLERID(num)})})
 same => n,Set(ATT_READY=)
 same => n,AGI(agi://192.0.2.30:4573/start,${ATT_UUID},${CALLERID(num)},${ATT_ALLOW},${ATT_NOTE},${ATT_MODE})
 same => n,GotoIf($["${ATT_READY}" != "1"]?down)
 ; optional recording: see chapter 9 before you turn this on
 same => n,ExecIf($["${ATT_RECORD}" = "1"]?MixMonitor(attendant/${ATT_UUID}.wav))
 same => n,AudioSocket(${ATT_UUID},192.0.2.30:9092)
 same => n,StopMixMonitor()
 same => n,AGI(agi://192.0.2.30:4573/result,${ATT_UUID})
 same => n,GotoIf($["${ATT_ACTION}" = "transfer"]?xfer)
 same => n,GotoIf($["${ATT_ACTION}" = "fallback"]?down)
 same => n(bye),Hangup()
 same => n(xfer),Dial(${ATT_DIAL},25)
 ; nobody answered: back to the attendant, which picks up the same conversation
 same => n,Set(ATT_NOTE=transfer_failed:${ATT_UUID})
 same => n,Goto(start)
 same => n(down),NoOp(Attendant unreachable or gave up: ringing the house)
 same => n,GotoIf($["${ATT_MODE}" = "internal"]?bye)
 same => n,Dial(PJSIP/101@nec-sl2100&PJSIP/102@nec-sl2100&PJSIP/103@nec-sl2100&PJSIP/104@nec-sl2100&PJSIP/105@nec-sl2100&PJSIP/106@nec-sl2100&PJSIP/107@nec-sl2100&PJSIP/108@nec-sl2100,60)
 same => n,Hangup()
; ---- nec-ai-attendant end ----
```

How it fits together:

* **`AGI(.../start, uuid, number, allowlisted, note, mode)`** tells the engine a call is coming. The
  engine sets `ATT_READY=1`. If the engine doesn't answer (stopped, crashed, restarting), `ATT_READY`
  stays empty and the call goes straight to **`down`**.
* **`AudioSocket(uuid, host:port)`** streams the call both ways as 8 kHz, 16-bit mono (slin) frames.
  AudioSocket doesn't answer the call itself, hence the `Answer()` at the top. It returns when the
  engine closes the socket.
* **`AGI(.../result, uuid)`** asks the engine what to do. It sets `ATT_ACTION` (`transfer`,
  `hangup` or `fallback`), and for a transfer `ATT_DIAL` (for example `PJSIP/103@nec-sl2100`),
  `ATT_TARGET` and `ATT_NAME`.
* **A missed transfer** loops back to `start` with `ATT_NOTE=transfer_failed:<previous uuid>`, so
  the engine knows it is the same caller and carries on the same conversation ("Sorry, Alex's not
  picking up. Would you like to leave a message?"). After three rounds the call ends.
* **`fallback`** is what the engine returns when it can't carry on (the LLM is down, for example).
  The caller hears "I'll ring the house for you now" and every phone rings for 60 s.
* **Internal calls never fall back** to ringing the house: someone at a house phone can just hang up
  and dial again.

!!! warning "Handle `fallback` in the dialplan"
    The first version of this dialplan only checked for `transfer`. When the engine gave up and said
    "I'll ring the house for you", the call simply hung up. Make sure `ATT_ACTION = fallback` goes to
    `down`.

### The allowlist

`DB_EXISTS(allowlist/<number>)` checks Asterisk's internal database. Add a known contact with:

```bash
asterisk -rx 'database put allowlist 0491570123 "Jordan"'
```

Allowlisted callers can be put through without being asked their name. The engine also keeps its own
allow and block lists, edited from the dashboard.

## Capturing a SIP trace

When something doesn't work, the first question is always "who sent what?". This script turns on
the PJSIP logger for 90 seconds while you make a test call, then prints the dial steps and SIP
responses:

```bash
#!/usr/bin/env bash
# Captures the SIP messages of one test call on FreePBX (CT 130). Run on the Proxmox host,
# then make the call within 90 s.
set -uo pipefail
CT=130
pct exec $CT -- asterisk -rx 'core set verbose 3' >/dev/null
pct exec $CT -- asterisk -rx 'pjsip set logger on' >/dev/null
start=$(pct exec $CT -- bash -c "wc -l < /var/log/asterisk/full")
echo "Recording SIP for 90 s: make the test call now..."
sleep 90
pct exec $CT -- asterisk -rx 'pjsip set logger off' >/dev/null
pct exec $CT -- bash -c "tail -n +$((start + 1)) /var/log/asterisk/full" > /root/sip-trace.txt
echo "== dial steps =="
grep -E 'Dial\(|is ringing|answered|Everyone is|DIALSTATUS|Called|cause|Unable' /root/sip-trace.txt \
  | grep -v OPTIONS | tail -n 20
echo "== who hung up =="
grep -nE '^(BYE|CANCEL) sip:|Transmitting SIP request|Received SIP request' /root/sip-trace.txt \
  | grep -B1 -E 'BYE|CANCEL' | tail -n 10
echo "(full trace saved in /root/sip-trace.txt)"
```

The "who hung up" lines answer the most useful question for dropped calls: if the BYE was
**received** from the SL2100, the SL2100 ended the call; if it was **transmitted** by Asterisk, look at
Asterisk (see [chapter 10](10-troubleshooting.md#outside-calls-drop-after-3040-seconds)).
