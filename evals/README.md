# Evaluation catalog

All 19 IDs below are **required**. Each row or section in a suite inherits the rules here and its suite's context, prerequisites and cleanup. Start each ID at `NOT_RUN` in the [report](../templates/evaluation-report.md). Record status, context, time, actual command or operator action, observed result, redacted evidence, cleanup and notes or remedy for each attempt. Use the latest verified result for totals. Preserve earlier failures in the local history.

| Suite | IDs | Coverage |
| --- | --- | --- |
| [Preflight](preflight.md) | PRE-01, PRE-02 | VM, media, destination, resources, connectivity and approval |
| [Pre-reboot](pre-reboot.md) | SYS-01 | Installed storage and complete boot chain |
| [Post-boot](post-boot.md) | SYS-02, SYS-03, SYS-04, SYS-05 | Real boot, identity, privilege, networking, clock and services |
| [Remote desktop](remote-desktop.md) | DESK-01, DESK-02 | Authenticated i3 session, usability and disconnect survival |
| [Development](development.md) | DEV-01, DEV-02 | Unprivileged tools, build, container workflow and cleanup |
| [Browser](browser.md) | WEB-01, WEB-02 | Native Firefox, local interaction and headless independence |
| [Security](security.md) | SEC-01, SEC-02, SEC-03 | Authentication, listener scope, sudo policy and external boundary |
| [Resources](resources.md) | RES-01, RES-02 | Capacity, idle measurements, package and service budget |
| Final review below | DOC-01 | Evidence quality, reproducibility and handoff |

## Scoring and evidence

- **PASS** requires every stated condition and evidence, including requested operator observations and cleanup. Installation or configuration alone is insufficient.
- **FAIL** means a performed check contradicts a requirement. Stop dependent work, identify the remedy and retest after correction.
- **BLOCKED** means a prerequisite, access, operator confirmation or decision is missing. Record the owner and unblock action.
- **NOT_RUN** means pending execution. An operator-dependent item remains pending or blocked until confirmed.
- **NOT_APPLICABLE** is for genuinely inapplicable optional checks only, with rationale. Required tests cannot use it.

Separate optional tests from the required count. Use read-only inspection first, run ordinary tests as agent, elevate only for protected inspection or approved administration. Keep only sanitized summaries. Never use external test targets for browser fixtures or perform network probing. Clean only artifacts created by this run, even after failure. A missing required pass means **partially validated**.

## DOC-01 · Final record integrity

**Required · Phase 6, guest records and operator review.** Start with the private report, plan, decisions, inventory and evidence from earlier phases. Read-only review needs no cleanup.

Reconcile every ID with the catalog, including a provisional DOC-01 row. Verify timestamps, guest identity, revision, kernel, storage, packages and versions, service states, configuration changes, sources, defaults and exceptions, all attempts and operator confirmations. Check measurement conditions, actual values, risks, unresolved actions, recovery and continuation instructions and the external agent statement. Inspect for secrets and verify private access. Do not attach raw logs.

Pass when the record is complete, sanitized, readable and internally consistent, even if other tests have documented blockers. Record review time, paths, discrepancies corrected and reviewer confirmation. Update DOC-01 and recount once. If incomplete or sensitive, withhold delivery, remove sensitive copies safely, notify the operator of exposure, reconcile missing entries and review again. Accept only 19 required passes.
