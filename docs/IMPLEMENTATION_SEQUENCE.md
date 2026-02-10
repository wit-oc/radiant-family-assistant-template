# Implementation Sequence (MVP -> Template)

## Recommendation
Build a working household MVP first, then templatize.

Rationale:
- lower design risk
- validates real-world friction
- avoids premature abstraction

## Phase 1 — MVP (single household)
1. Contact allowlist enforcement
2. Shared/private memory partitioning
3. Meal planning + shopping note workflow
4. Calendar capture with confidence gates
5. Group iMessage notification stream controls
6. Weekly KPI reporting

## Phase 2 — Harden
1. Improve false-positive controls and cooldowns
2. Add audit dashboards
3. Add rollback toggles and incident playbook

## Phase 3 — Templatize as OpenClaw skill
1. Extract variables/mappings into config schema
2. Create install/setup runbook
3. Add profile presets (family-lite / family-full)
4. Add validation tests + sample config

## Phase 4 — Productization decision
- open source starter + optional premium support,
- or paid packaged offering after 2-3 successful household pilots.

## Success gates
- 30 days stable operation
- no privacy boundary incidents
- measurable household logistics value
- acceptable token/chatter footprint
