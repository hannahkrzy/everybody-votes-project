# Team Communication and Reconstructed Design Discussion Notes

CS 5001 | Everybody Votes | Fall 2026

We communicated approximately weekly through text and Zoom and met outside class. The weekly summaries below were reconstructed from project documents and recollection rather than recorded as formal meeting minutes. They summarize design work and decisions and do not establish that a meeting occurred every week. Our advisor was available as needed; no formal advisor meetings occurred. The November 17 rehearsal is documented separately in the [run sheet](../Presentation/Run_Sheet.md).

## Reconstructed design decisions

These are design outcomes, not dated meeting minutes.

| Topic | Decision / follow-up |
|---|---|
| Scope | Guest and registered voting, scheduled polls and gated results form the core; personal features are Should features. |
| Architecture | Single Flask/Jinja2/SQLite application; C1/C4/C5 Hannah, C2/C3/C6 Aryan. |
| Vote integrity | Use transactions and unique constraints; preserve guest identity at login; test uncertain writes and duplicate requests in spring. |
| Privacy | Optional broad demographics; suppress the entire breakdown when any nonempty group has fewer than five votes. |
| Planning | Reserve integration and stabilization time; verify hosting requirement and proposed performance/usability targets. |

See the [design notebook](../notebooks/krzywkowski_notebook.md) for reconstructed individual weekly activity.

## Documented rehearsal — November 17

The [run sheet](../Presentation/Run_Sheet.md) records a joint rehearsal of 8:33 and live practice of 4:52 including questions. We identified speaking pace, audio consistency, transitions and optional-feature explanations as improvement areas. Planned follow-up was to retest audio, practice the handoff and check offline playback.

## Follow-up for spring

Use weekly check-ins to review component interfaces, open issues, test evidence and task ownership. Hannah coordinates C1/C4/C5; Aryan owns C2/C3/C6. This is a proposed working routine, not a claim of completed meetings.
