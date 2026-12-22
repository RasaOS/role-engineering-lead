# Changelog — role-engineering-lead

## 0.2.0 — 2026-12-05

Role `engineering-lead` version 2 (galt crew-flow hardening R36 B, galt#1518). `prompt.md`: step 0 checks the integrator first (`galt agent ls`; wake it if off, else one needs-you naming the repo); step 8 every develop item ends with a PR handed to the integrator (`--deploy lower` where the repo has one, else `--deploy release`), a builder that cannot push hands its branch to the lead, and approvals are asked of the person only for Live Production (vsi-web prod, vsi-ios App Store); step 8 also: galt ships `--deploy release`, any other repo with no lower target merges only and releases only when the person asks, and a Live Production release is a separate ask (reviewer-8 M1); step 9 a request is done only when its PRs are merged and deployed. Steps 0, 8 and 9 mirror galt `router/src/crew/leads.ts`; the Live Production sentences are in galt's copy only as of galt#1521 (without the M1 wording).

## 0.1.0 — 2026-10-28

First release: the crew lead `engineering` as a role in the one role list (tenant ADR 2026-10-28-one-role-list). Role `engineering-lead` version 1. `prompt.md` is the card's body, byte for byte from galt `router/src/crew/leads.ts` + bus-contract `CREW_BASE_LEADS` at origin/main `737a098`; `role.json` `crew` holds its card fields.
