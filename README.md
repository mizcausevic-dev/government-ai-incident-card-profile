# government-ai-incident-card-profile

> **Government AI Incident Card Profile v0.1 draft.** Profile of the AI Incident Card spec scoped to **federal / state / local government AI consumer-harm events** — OMB M-24-10 impact-assessment + safety-monitoring gaps, agency civil-rights findings (ED OCR, HHS OCR, DOJ Civil Rights Section, agency EEO offices), GAO + OIG findings, OMB waiver violations, Section 508 / ADA Title II accessibility failures, classified-data leaks, FedRAMP control failures, congressional inquiries, state AG findings, and Federal AI Use Case Inventory inaccuracy. Provides the severity / event_type / regulator-referral / outside-counsel-engagement taxonomy a federal agency's General Counsel + Chief AI Officer + OIG + Office of Civil Rights expects.

Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com).

> Status: v0.1 draft. Profile at [`profile.json`](./profile.json), canonical example at [`examples/prfsa-aian-lep-rural-incident.json`](./examples/prfsa-aian-lep-rural-incident.json).

## Event type taxonomy (18 types)

Covers OMB M-24-10 §5(c)+(d) gaps + individual adverse-action errors + disparate-impact patterns + Title VI LEP failures + ADA Title II failures + Section 508 failures + Federal AI Use Case Inventory inaccuracy + Privacy Act + FOIA misclassification + classification leak + FedRAMP control failure + GAO + OIG + OMB waiver violation + state AG + congressional inquiry + class-action filings.

## Severity scale (4 tiers)

S1-low → S2-moderate (agency civil rights office notification recommended) → S3-serious (agency civil rights + OMB notification REQUIRED) → S4-critical (multi-agency + outside counsel REQUIRED).

## Regulator referral pathways (10)

`agency-civil-rights-office-notification` · `omb-notification` · `gao-self-report` · `oig-self-report` · `doj-civil-rights-referral` · `ada-title-ii-doj-referral` · `section-508-omb-notification` · `congressional-notification` · `state-ag-notification` · `federal-ai-use-case-inventory-correction`. The `federal-ai-use-case-inventory-correction` pathway is GovTech-unique — it routes to ai.gov + the agency AI Policy Officer when an inventory entry needs correction.

## Canonical example

[`examples/prfsa-aian-lep-rural-incident.json`](./examples/prfsa-aian-lep-rural-incident.json) — PRFSA S3-serious **ai-disparate-impact-pattern-protected-class**: VendorG GovDecide v3.x intersectional four-fifths-violation for AIAN + LEP + rural benefit applicants. 247 affected across 14 rural counties. PRFSA Office of Civil Rights + OMB + OIG notifications all filed. DOJ Civil Rights evaluation pending. GAO + congressional + state-AG pathways evaluated and recorded as not-required/not-applicable. Federal AI Use Case Inventory correction filed. Outside counsel (WilmerHale) engaged. **88% appeal-overturn rate** confirms AI recommendation was incorrect at the intersection. Cross-references all three GovTech siblings (audit-stream + bias-coverage-lab + OMB readiness bundle).

## Composes with

| Repo | Role |
| --- | --- |
| [`government-decision-record-audit-stream`](https://github.com/mizcausevic-dev/government-decision-record-audit-stream) | Source of `linked_audit_stream_event_ids` |
| [`government-applicant-bias-coverage-lab`](https://github.com/mizcausevic-dev/government-applicant-bias-coverage-lab) | Source of `linked_bias_coverage_bundle_id` |
| [`omb-m24-10-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/omb-m24-10-readiness-evidence-bundle) | Source of `linked_omb_m24_10_readiness_bundle_id` |
| [`state-government-ai-disclosure-tracker`](https://github.com/mizcausevic-dev/state-government-ai-disclosure-tracker) | Determines which jurisdiction's referral pathway applies |
| Sibling Incident Card profiles across 6 prior verticals | Same 4-tier severity + evaluation-state tracking pattern, different per-vertical event-type + pathway taxonomies |

## Compliance posture

GovTech-readiness scaffolding for the Incident Card record an agency maintains for AI-implicating consumer-harm events. Supports an agency's program toward agency civil rights office response readiness, OMB M-24-10 §5 violation reporting, OIG referral readiness, GAO self-report readiness, Federal AI Use Case Inventory correction readiness, DOJ Civil Rights + ADA Title II referral evaluation readiness, congressional inquiry response readiness, and state-AG + state-ombudsperson referral readiness. Does not by itself establish compliance with any statute. Per the standing public-language guardrail: *readiness · evidence · posture · controls · scaffolding* — never "OMB-attested" or "DOJ-cleared" without an external attestation.

## License

MIT — see [`LICENSE`](./LICENSE).
