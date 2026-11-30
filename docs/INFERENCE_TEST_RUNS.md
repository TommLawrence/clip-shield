# Inference test run log

This log separates observed inference results from model readiness and from
unverified repository notes. A run is a local-only pass only when a completed
response shows all three routing inspector values:

- Actual inference source: `ON_DEVICE`
- Selected mode: `ONLY_ON_DEVICE`
- Fallback: `No`

Model availability, a preparation percentage, or “Chrome Prompt API detected”
alone is not a successful inference.

## Results

| Date | Origin | Mode | Status | Evidence / notes |
| --- | --- | --- | --- | --- |
| 2026-11-30 18:22 EAT | Hosted demo (`clipshield.base44.app`) | `ONLY_ON_DEVICE` | **PASS** | Chrome desktop 158.0.8127.89 (64-bit); built-in synthetic IT support ticket; actual source `ON_DEVICE`; fallback `No`; latency 60,516 ms; 10 masked entities; 832 sanitized characters sent; model readiness On-device ready. Cloud model `gemini-3.8-flash` is shown as the configured fallback target, not the actual inference source. Device class and App Check state for this run were not captured. Evidence: [routing inspector](evidence/on-device-routing-inspector.png) and [analysis result](evidence/on-device-analysis-result.png). |
| 2026-11-30 | Hosted demo (`clipshield.base44.app`) | `ONLY_ON_DEVICE` | Incomplete prior attempt; no inference run | In an earlier inspection, no built-in scenario had been loaded; source was `Pending`, fallback was not run, and readiness was “On-device not prepared.” No readiness error was captured. This is separate from the successful 18:22 run. |
| Not recorded | Hosted demo | `ONLY_IN_CLOUD` | Repo-reported verified | The README reports a hosted cloud response with source `IN_CLOUD`; App Check showed the Enterprise provider active, site key loaded, and debug mode inactive. The original run date, Chrome version, and scenario are not recorded here. |
| Not recorded | Hosted demo | `PREFER_ON_DEVICE` | Not recorded | Hybrid local-first mode. Record the actual source and fallback returned for the request; do not infer the route from the selected mode. |
| Not recorded | Hosted demo | `PREFER_IN_CLOUD` | Not recorded | Hybrid cloud-preferred mode. Record the actual source and fallback returned for the request; do not infer the route from the selected mode. |
| Not recorded | Local checkout | Any mode | Not recorded | No local inference run evidence is available in this log. Record the local origin, browser, mode, actual source, fallback, App Check result, and any readiness error after testing. |

## Run record template

Copy this block for each completed or attempted inference run. Use only a built-in
synthetic scenario. Do not include raw input, secrets, personal data, or the
rehydration vault in this log.

```text
Date/time and timezone:
Origin: hosted / local (include localhost port if local)
Browser and version:
Device class:
Synthetic scenario:
Protection policy:
Selected mode:
Actual inference source:
Fallback:
Model readiness before run:
Readiness error (if any):
App Check provider / site key / debug mode:
Result: pass / fail / incomplete
Evidence: routing inspector fields only; no prompt or sensitive content
```

For `ONLY_ON_DEVICE`, mark **pass** only when the completed request reports
`ON_DEVICE`, `ONLY_ON_DEVICE`, and fallback `No`. If preparation is still running,
record the progress and leave the inference result incomplete. If a local-only
request fails closed, record the error without describing it as a cloud or local
inference success.

## Automated checks

Automated test-suite results belong here only after the commands have actually
been run. The documented commands are `npm run lint`, `npm test`, and
`npx base44 build`; no new result is implied by listing them.

