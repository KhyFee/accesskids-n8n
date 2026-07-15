# Contributing to accesskids-n8n

Thanks for considering a contribution. This is a small, focused v1 — please
keep changes scoped to the Quick-Phrase Assistant lane described in the
README unless you're picking up work from [`docs/roadmap.md`](docs/roadmap.md).

## Getting set up

1. Fork and clone the repo.
2. Import [`workflows/quick-phrase-handler.json`](workflows/quick-phrase-handler.json)
   into your own n8n instance and activate it.
3. Open [`frontend/index.html`](frontend/index.html) directly in a browser
   (or host it on your local network) and point it at your webhook URL.

No build step, no package manager, no API keys required for the default
setup — see the README for details.

## Making changes

- **Frontend** (`frontend/index.html`): plain HTML/CSS/JS only, no
  frameworks or bundlers. Keep tap targets ≥64×64px, font sizes ≥18px, and
  WCAG AA contrast on any new buttons or text.
- **Workflow** (`workflows/quick-phrase-handler.json`): after editing in the
  n8n UI, re-export the workflow as JSON (Workflow menu → Download) and
  commit the updated file so others can import it directly.
- **Docs**: update `docs/architecture.md` if you change the node graph, and
  `docs/roadmap.md` if you're implementing part of a future lane.

## Pull requests

- Describe what you changed and why in plain language.
- If you touch the workflow, include a fresh sample log entry or
  request/response example showing it still works end-to-end — this
  project favors real captured output over screenshots.
- Keep PRs scoped to one change at a time.

## Reporting issues

Open a GitHub issue with what you expected vs. what happened. If it's a
workflow issue, include the relevant n8n execution log (redact any personal
data first).
