# AccessKids Roadmap

AccessKids v1 ships one working lane: **Quick-Phrase Assistant** for
non-verbal or speech-delayed children (this repo). The broader AccessKids
concept covers two more assistive lanes, described here for direction —
neither is built in this pass.

## Lane 1 — Quick-Phrase Assistant (shipped, this repo)

Tap a large, high-contrast button to speak a common need out loud and alert
a caregiver. See the main [README](../README.md).

## Lane 2 — Vision-impaired support (not built)

Concept: help a low-vision or blind child navigate a shared physical space
(classroom, home) and identify objects/people.

Possible v2 shape:
- Phone camera + on-device or API-based object/text recognition
  (e.g. a free-tier vision API, or on-device model for offline use)
- Same n8n backend pattern: webhook receives a recognition request, an
  HTTP Request node calls the vision API, result is spoken back via the
  same Web Speech API pattern used in v1
- Caregiver notification only for exceptions (e.g. child leaves a
  geofenced area), not routine use, to avoid alert fatigue

## Lane 3 — Hearing-impaired support (not built)

Concept: surface important ambient sounds (doorbell, smoke alarm, someone
calling the child's name) as visual/haptic alerts for a child who can't
hear them.

Possible v2 shape:
- A sound-classification model (e.g. via a phone mic) posts detected event
  types to the same n8n webhook pattern
- Visual flash + haptic vibration on the child's device, replacing the
  audio-notification role that ntfy.sh plays for caregivers in v1
- Priority routing reused as-is from the v1 Switch node pattern (a smoke
  alarm should behave like today's "high priority" phrases)

## Why phrase-first

The Quick-Phrase Assistant was picked as v1 because it needed the fewest
external dependencies (no camera, no audio classification, no paid API) to
demonstrate the full communicate → notify → log loop end-to-end, and that
loop is the shared backbone the other two lanes will reuse.
