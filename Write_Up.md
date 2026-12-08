# Write-up: Features, Prioritization and Success Metrics

## Proposed features

1. **Prioritized queue.** Alerts are grouped by root cause and ranked by exposure, data sensitivity and activity, with the reason shown.
2. **Investigation.** One view shows evidence, change timeline, owner and blast radius.
3. **Safe fix and verify.** Preview what the fix may break, apply it with approval, rescan, then fix the source code.

**Original idea: Fix Impact Preview.** Before acting, the engineer sees which recent callers would lose access. It answers a question that can stall a fix: “What will this break?”

## Prioritization

| Priority | Features | Why |
|:--|:-----|:---|
| P0 (MVP) | Explainable ranking, grouping, evidence and timeline, owner, guided manual fix, rescan, audit log | Completes the core job with low risk |
| P1 | Fix Impact Preview, approved one-click fix, rollback, ticket and chat handoff | High value, but needs write access and trust |
| P2 | Infrastructure code pull request, suppression rules with expiry, automation for repeat low-risk cases | Prevents recurrence once fixes prove reliable |

**Out of scope for the first release:** custom detection rules, compliance reporting, automatic fixes without approval.

## Success metrics

Targets are proposals, to be confirmed after a two to four week baseline.

- **Primary:** median time from critical alert to verified fix, down 40%.
- **Triage speed:** median time to first decision under 10 minutes.
- **Quality:** reopened within 30 days under 5%.
- **Noise:** alerts per root-cause group, and share closed as false positive.
- **Guardrail:** production incidents caused by a fix, target zero.
