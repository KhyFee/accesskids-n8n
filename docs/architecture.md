# Architecture — Quick-Phrase Assistant (v1)

## Flow

```mermaid
flowchart TD
    A["Child taps a phrase button\n(frontend/index.html)"] --> B["Web Speech API\nspeaks the phrase instantly"]
    A --> C["POST /webhook/quick-phrase\n{ phraseId }"]
    C --> D["Webhook Trigger node\n(n8n)"]
    D --> E["IF node\nhigh vs normal priority"]
    E --> F["Set node: Map Phrase Details\nphraseText + priority + timestamp"]
    F --> G["HTTP Request node\nntfy.sh push notification"]
    G -->|success or failure, never blocks| H["Code node: Log Event\nappends JSON line to local log"]
    G -.->|on failure| H
    H --> I[("~/.accesskids/quick-phrase-log.jsonl")]

    style B fill:#15803D,color:#fff
    style G fill:#1D4ED8,color:#fff
    style H fill:#6D28D9,color:#fff
```

## Why speech happens client-side, not as an n8n HTTP node

The project brief calls for a TTS step in the n8n workflow, and also asks to
default to the browser-native Web Speech API for zero setup cost. Those two
asks are in tension: Web Speech API (`window.speechSynthesis`) only exists
inside a browser tab — it is not a REST endpoint an `HTTP Request` node can
call from the n8n server process.

v1 resolves this by speaking the phrase **immediately, client-side**, the
moment the button is tapped — before the network request to n8n even
resolves. This is strictly better for the "immediate confirmation" goal in
the spec: the child hears the phrase even if the n8n instance is offline,
the caregiver's phone has no signal, or the webhook times out. n8n's job is
narrowed to what a server is actually good at: routing, notifying, and
logging.

The `HTTP Request` node in the workflow is used for the caregiver push
notification (ntfy.sh), not TTS. If a future iteration needs server-side
speech (e.g. to play audio on a shared caregiver speaker rather than the
child's own device), swap in an ElevenLabs or similar HTTP-callable TTS node
right after "Map Phrase Details" — the rest of the graph is unaffected.

## Failure handling

- **ntfy.sh unreachable** — the `Notify Caregiver` node is set to continue
  the workflow on error rather than halt it, so a dead network connection
  never blocks logging.
- **n8n unreachable at all** — the phrase was already spoken client-side by
  the time the fetch is attempted, so the child is never met with silence;
  the front-end simply surfaces a status message that the caregiver alert
  didn't go through.

## Node-by-node

| Node | Type | Responsibility |
|---|---|---|
| Webhook - Phrase Tapped | `n8n-nodes-base.webhook` | Receives `{ phraseId }` from the front-end, responds immediately |
| Priority Check (IF) | `n8n-nodes-base.if` | Routes on whether `phraseId` is one of the high-priority phrases (bathroom/hurt/help); both branches converge on the next node |
| Map Phrase Details | `n8n-nodes-base.set` | Resolves `phraseId` → `phraseText` + `priority`, stamps `receivedAt` |
| Notify Caregiver (ntfy.sh) | `n8n-nodes-base.httpRequest` | Sends a push notification to the caregiver's ntfy topic, urgent priority for high-priority phrases |
| Log Event | `n8n-nodes-base.code` | Appends `{ timestamp, phraseId, phraseText, priority, notified }` as a JSON line to a local log file |

### A note on the Switch → IF change

v1 originally used a `Switch` node in "expression" mode with 8 outputs (one
per phrase) to route on `phraseId`. Testing against a real n8n instance
surfaced a version-specific limit — that instance's `Switch` node capped out
at 4 outputs regardless of the `numberOutputs` parameter, so `water` (output
index 4) and beyond failed with `"The output 6 is not allowed. It has to be
between 0 and 3!"`. Since the actual `phraseId` → text/priority mapping
already lives in the `Map Phrase Details` Set node's lookup table (correct
regardless of which branch a Switch node would have sent it down), the
8-output Switch added risk without adding correctness. It was replaced with
a 2-output `IF` node that classifies high vs. normal priority — a
well-supported, version-safe shape that still demonstrates real
priority-based routing.

See [`../samples/sample-log.json`](../samples/sample-log.json) for real
captured output and the README's Demo section for a full request/response
walkthrough.
