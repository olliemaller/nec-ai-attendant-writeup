# 8. Home Assistant

Home Assistant plays two parts:

1. **House control from house phones.** Pick up any desk phone, dial 900, and ask "Is the garage
   light on?" or "Set the study to 21 degrees". The attendant passes the request to Home
   Assistant's conversation agent and reads out the answer.
2. **Announcements and notifications.** The engine fires an event at every stage of a call, and
   Home Assistant automations decide what to do with it: announce the caller on the speakers,
   flash a light, or send a phone notification when a message is left.

The [ha-nec-pbx](https://github.com/olliemaller/ha-nec-pbx) integration adds the SL2100 itself to
Home Assistant, and can show the attendant's calls and messages through the engine's HTTP API.

## A token for the engine

Create a dedicated Home Assistant user for the attendant (not an administrator, unless you want phone approvals or message alerts, which need one), and a long-lived
access token for it (Profile → Security → Long-lived access tokens). Store the token in a file only
the engine can read, never in the config file or a repository:

```bash
#!/usr/bin/env bash
# Installs the Home Assistant token for the attendant (CT 120) and restarts it.
# Expects the token in /root/ha_token; shreds that copy afterwards.
set -euo pipefail
src=/root/ha_token
[ -s "$src" ] || { echo "No token at $src"; exit 1; }
pct push 120 "$src" /etc/nec-ai-attendant.ha-token
pct exec 120 -- bash -c 'chown root:nec-ai-attendant /etc/nec-ai-attendant.ha-token \
  && chmod 640 /etc/nec-ai-attendant.ha-token && systemctl restart nec-ai-attendant'
shred -u "$src" 2>/dev/null || rm -f "$src"
echo "token installed"
```

Without a token the engine still answers calls; house control and announcements are simply off.

## House control: the conversation API

For house phones, and callers who have passed the checks, the model gets a fourth tool, `house_control(request)`. The engine sends
the request, in plain words, to Home Assistant's conversation API and gives the model the spoken
answer to relay:

```python
from typing import Any

import httpx


async def ha_converse(ha_url: str, token: str, agent_id: str, request: str,
                      conversation_id: str | None = None) -> dict[str, Any]:
    """Send an internal caller's request to Home Assistant Assist and return its spoken answer."""
    payload: dict[str, Any] = {"text": request, "language": "en", "agent_id": agent_id}
    if conversation_id:
        payload["conversation_id"] = conversation_id  # follow-ups ("and the kitchen?") keep context
    async with httpx.AsyncClient(timeout=8) as client:
        resp = await client.post(f"{ha_url.rstrip('/')}/api/conversation/process", json=payload,
                                 headers={"Authorization": f"Bearer {token}"})
        resp.raise_for_status()
        result = resp.json()
    response = result.get("response", {})
    speech = response.get("speech", {}).get("plain", {}).get("speech", "")
    return {"ok": response.get("response_type") != "error", "result": speech,
            "conversation_id": result.get("conversation_id")}
```

Why go through Home Assistant's own agent rather than give the phone's model a list of entities?

* **Home Assistant already knows the house:** areas, aliases, which entities are exposed to Assist.
  The phone's model only has to pass the request on.
* **Permissions stay in Home Assistant.** Only entities exposed to Assist can be touched, and the
  attendant's user can be limited further.
* **The phone prompt stays short and cached.** Hundreds of entity names in the system prompt would
  slow every reply.

Use whichever conversation agent you like (`agent_id`): the built-in Assist agent, or an LLM-backed
one. The engine keeps the `conversation_id` for the length of the call, so follow-ups work.

### What it will never do

`house_control` is refused, in code, for:

* **every outside call, unless the caller has proved who they are** (voice, PIN and phone approval,
  as set up). Otherwise the tool isn't even offered to the model, and if the model calls it anyway
  the engine refuses;
* **security-sensitive requests, even from inside:** anything matching unlock, disarm, arm, alarm
  code, PIN, garage, gate, door lock, security system or camera. The reply is "That can't be done
  over the phone: it has to be done in the Home Assistant app." A desk phone has no idea who is
  holding it.

"Internal" is checked too: a call only counts as internal if it came in on 900 *and* its caller
number is an extension in the directory.

## Events

The engine fires `nec_ai_attendant_call` on the Home Assistant event bus (through the REST API) at
each stage of a call:

| `stage` | When | Useful data |
|---|---|---|
| `answered` | the attendant picks up | `caller`, `mode` |
| `transfer` | the caller is being put through | `caller_name`, `target`, `extension` |
| `message` | a message has been saved | `caller_name`, `message`, `target` |
| `ended` | the call is over | `outcome` |

Events are sent in the background: a slow or offline Home Assistant never holds up a call. (The
first version waited for the event before transferring, and a slow Home Assistant added seconds to
every transfer.)

### Announce who is being put through

```yaml
alias: Announce attendant transfers
description: Say who is calling on the speaker in the room being rung.
triggers:
  - trigger: event
    event_type: nec_ai_attendant_call
    event_data:
      stage: transfer
actions:
  - variables:
      who: "{{ trigger.event.data.caller_name | default('Someone', true) }}"
      speaker: >-
        {{ {'103': 'media_player.alex_room', '106': 'media_player.sam_room'}
           .get(trigger.event.data.extension | string, 'media_player.kitchen') }}
  - action: tts.speak
    target:
      entity_id: tts.piper
    data:
      media_player_entity_id: "{{ speaker }}"
      message: "{{ who }} is on the phone for you."
mode: queued
```

### Tell someone they have a message

```yaml
alias: Attendant message notification
triggers:
  - trigger: event
    event_type: nec_ai_attendant_call
    event_data:
      stage: message
actions:
  - action: notify.mobile_app_alex_phone
    data:
      title: "Message from {{ trigger.event.data.caller_name }}"
      message: >-
        {{ trigger.event.data.message }}
        {% if trigger.event.data.caller %}(from {{ trigger.event.data.caller }}){% endif %}
mode: queued
```

Messages are saved by the engine before the event is sent, so a message is never lost if Home
Assistant is down; they are also on the dashboard.
