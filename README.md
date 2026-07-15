# AccessKids — Quick-Phrase Assistant (v1)

A non-verbal or speech-delayed child often knows exactly what they need but
has no fast way to say it. Standard AAC (augmentative and alternative
communication) devices exist, but they're expensive, require setup, or
aren't within reach in the moment a child is hurt, hungry, or scared. This
project is a zero-cost, zero-signup starting point: one tap on a large,
high-contrast button speaks the phrase out loud immediately and — when a
caregiver isn't in the room — pings them with a notification, so the child
is never left unheard.

This is **v1** of a larger AccessKids concept. It ships one complete,
working lane end-to-end: the Quick-Phrase Assistant. Two more lanes
(vision-impaired and hearing-impaired support) are scoped as future work in
[`docs/roadmap.md`](docs/roadmap.md), not built here.

## What happens when a child taps "Hurt"

The child taps the red **Hurt** button. Two things happen at once: the
browser speaks "I am hurt" out loud immediately via the Web Speech API — no
network round-trip needed, so the child gets confirmation instantly even on
a bad connection — and a webhook fires to the local n8n workflow with just
`{ "phraseId": "hurt" }`. n8n's Switch node routes it, a Set node resolves
`hurt` to its full phrase text and marks it **high priority**, and an HTTP
Request node sends an urgent push notification to the caregiver's ntfy.sh
topic so they know to come check even from another room. Whether or not
that notification succeeds, a Code node appends the event — timestamp,
phrase, priority — to a local JSON log, so there's always a record of what
was communicated and when. See [`docs/architecture.md`](docs/architecture.md)
for the full flowchart.

## Demo

### Sample request/response walkthrough

Real example captured from a local test run against an active n8n instance
(see [`samples/sample-log.json`](samples/sample-log.json) for the full
logged history of all 8 phrases):

```
POST /webhook/quick-phrase
Body: { "phraseId": "hurt" }

→ Spoken locally (Web Speech API): "I am hurt"
→ Webhook response: { "message": "Workflow was started" }
→ ntfy.sh notification sent to topic "accesskids-alerts":
    Title: AccessKids alert (high)
    Priority: urgent
    Body: I am hurt
→ Logged: 2026-07-15T05:42:47.702-04:00 | hurt | high | notified: true
```

This run also surfaced a real, honest limitation worth calling out: the
n8n instance used for testing sandboxes the Code node and disallows the
`fs` module by default (`"logError": "Module 'fs' is disallowed [line
23]"` in the sample log), so the event was captured and the caregiver was
still notified, but the local JSON-lines file write was skipped rather than
failing the whole run. See ["Persisting the log"](#persisting-the-log)
below for how to enable it, or swap in Google Sheets instead.

### Written walkthrough

See ["What happens when a child taps 'Hurt'"](#what-happens-when-a-child-taps-hurt)
above — it ties the front-end tap, the n8n graph in
[`docs/architecture.md`](docs/architecture.md), and the logged output in
[`samples/sample-log.json`](samples/sample-log.json) into one story.

## Setup

No build step, no bundler, no required API keys.

1. **Import the workflow** — in your n8n instance: Workflows → **⋮** menu →
   Import from File → select
   [`workflows/quick-phrase-handler.json`](workflows/quick-phrase-handler.json).
2. **Activate/publish it** — depending on your n8n version this is either a
   simple Active toggle, or a **Publish** button (newer n8n versions) —
   click it and confirm the version dialog. Note the webhook URL n8n shows
   you (something like `http://localhost:5678/webhook/quick-phrase`).
3. **(Optional) use your own caregiver notification topic** — the workflow
   ships hardcoded to the `accesskids-alerts` ntfy.sh topic. Many n8n
   instances block workflows from reading environment variables
   (`N8N_BLOCK_ENV_ACCESS_IN_NODE`), so rather than an env var, pick your
   own hard-to-guess topic name and edit the URL directly in the "Notify
   Caregiver (ntfy.sh)" node (`https://ntfy.sh/<your-topic>`). Subscribe to
   that topic in the [ntfy app](https://ntfy.sh/) or at that same URL in a
   browser to receive alerts. No account needed either way.
4. **Open the front-end** — open [`frontend/index.html`](frontend/index.html)
   directly in a browser (double-click it, or host the `frontend/` folder on
   your local network for use on a tablet).
5. **Point it at your webhook** — type your webhook URL from step 2 into the
   "n8n webhook URL" field at the bottom of the page and click Save (it's
   remembered via `localStorage`). It defaults to
   `http://localhost:5678/webhook/quick-phrase`.
6. **Test it** — tap any button. You should hear it spoken immediately, and
   (if configured) see a notification arrive on your ntfy topic.

### Persisting the log

The "Log Event" Code node tries to append each event to a local JSON-lines
file (`~/.accesskids/quick-phrase-log.jsonl` by default, overridable via
`ACCESSKIDS_LOG_PATH`). This needs the `fs` builtin, which many n8n
instances disallow in the Code node sandbox by default — ours did during
testing (see the Demo section above). Two ways to get real persistence:

- **Self-hosted, and you control the process** — set
  `NODE_FUNCTION_ALLOW_BUILTIN=fs,path,os` as an environment variable when
  starting n8n. See [`.env.example`](.env.example).
- **Can't change instance-level settings (managed/cloud/locked-down
  instance)** — swap the "Log Event" Code node for a Google Sheets node
  instead, appending a row with the same fields
  (`timestamp`, `phraseId`, `phraseText`, `priority`, `notified`). This is
  the alternative the original spec called out for persistence beyond the
  local machine anyway.

Either way, the event is never lost from the workflow's perspective — the
node always returns the full entry as its output (visible in each
execution's log), regardless of whether the disk write succeeded.

### Testing it yourself

Since n8n runs locally, "live" here means *active and reachable via the
local webhook* — not a publicly hosted demo. Anyone who clones this repo,
runs their own n8n instance, and follows the setup steps above gets the same
working feature on their own machine.

## Roadmap

This repo covers the Quick-Phrase Assistant lane only. The vision-impaired
and hearing-impaired lanes of the broader AccessKids concept are described,
not built, in [`docs/roadmap.md`](docs/roadmap.md).

## Privacy

This is a demo/portfolio project, **not** a clinical AAC replacement and not
a medical device. Do not enter any real personal health information,
identifying details, or sensitive data into the front-end, the n8n
workflow, or the logs — the sample phrases are generic on purpose. If you
adapt this for real use with a real child, treat caregiver notification
topics and logs as containing sensitive information and secure them
accordingly (ntfy.sh topics are unlisted but not access-controlled by
default; the JSON log is stored in plain text on disk).

## Repo structure

```
accesskids-n8n/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── .env.example
├── workflows/
│   └── quick-phrase-handler.json
├── frontend/
│   └── index.html
├── docs/
│   ├── roadmap.md
│   └── architecture.md
└── samples/
    └── sample-log.json
```

## License

MIT — see [LICENSE](LICENSE).
