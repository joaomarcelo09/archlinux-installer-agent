# Checkpoints and approvals

Use a private working copy of the templates. For every checkpoint append UTC time, instruction revision, context, operator decisions, actions and results, changed paths, verification IDs, failures, deferrals and next safe action. Record observations separately from assumptions. Never store passwords or transcripts of private prompts.

## Progress ledger

| After phase | Minimum evidence to advance |
| --- | --- |
| 0 | PRE-01 pass, technical PRE-02 checks successful, discrepancies resolved and external boundary reviewed |
| 1 | PRE-02 pass with exact destructive scope, operator confirmation and disk identity |
| 2 | New UUIDs, mount tree, SYS-01 pass, offline identity, console access setup and network review |
| 3 | Reviewed package versions, enabled unit intent, sudoers validation, usable local login configured, closed unready paths, deferral list and current SYS-01 pass |
| 4 | Persistent readable handoff, operator informed, agent stopped |
| 5 | Installed root proven, actual test outcomes, cleanup, unresolved actions and measurements recorded |
| 6 | DOC-01 reviewed, totals reconciled, acceptance or partial validation communicated |

## Storage gate

Present the VM evidence, disk path, type, size, serial or stable by-id path where available, topology, signatures, existing mounts and proposed partitions. Explain which data will be lost. If a virtual disk lacks a serial, correlate independent observations with the operator's virtual hardware inventory. Stop if identity is uncertain.

Require the operator to explicitly confirm that exact destination and the listed operations. Permission to inspect, a general installation request or silence is insufficient. Record the scope and time, then re-identify the parent and each intended child immediately before writing. Compare with the expected state after each prior action. A new disk, unexpected signature, changed plan or interrupted destructive step requires a stop and review. Never replay an approval on resume.

## Other operator gates

- Confirm external isolation prerequisites before autonomous administration. Repeat the review for SEC-03.
- Obtain decisions on non-default locale or timezone, direct RDP, unavailable XRDP components, container alternatives, wider exposure, optional profiles and unresolved resource trade-offs. Keep the rationale and impact.
- Obtain the dedicated public key and arrange private password entry, with no logging. Test operator access only with the operator present. Missing confirmation leaves the relevant test pending.

## Persistent handoff

1. Prefer a private agent-owned directory on the **installed root**, for example `/home/agent/.local/state/arch-agent-os/<run-id>/`. Resolve it beneath the verified mount when outside the chroot. Record the installed path, not just its live prefix.
2. Save the reviewed plan, decisions, package versions, configuration summary and partial report there. Include root and ESP identifiers, last checkpoint, blocked work, open tests, access instructions and the next safe step. Exclude secrets, authentication files, unreviewed output and live state.
3. Preserve a clean export of reviewed instructions at the recorded revision or arrange independent retrieval by the operator. Exclude Git metadata, local overrides and run files. Reopen saved records as the intended reader, confirm permissions, then sync.
4. Tell the operator where to resume, how to recognize the installed root and how to use SPICE if it fails. End agent execution before reboot. After reboot use the saved phase and [recovery rules](recovery.md).
