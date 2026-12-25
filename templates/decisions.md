# Private decision and progress record

Run ID, VM, date, instruction revision, installed evidence path and current context —

## Boundary confirmations

Record each as confirmed, contradicted or unknown. Distinguish guest observation from operator confirmation. Never include secret values.

| Condition | Guest evidence | Operator confirmation and UTC | Limits or action |
| --- | --- | --- | --- |
| No host shares or redirected drives | | | |
| No physical-device passthrough | | | |
| No host SSH agent forwarding | | | |
| No host Docker socket | | | |
| No personal secrets | | | |
| Guest-root capability and NAT limitations understood | | | |

## Decision entry · repeat for each significant choice

- UTC, phase, decision ID, related requirement and test —
- Default, observed constraint, current upstream source and version —
- Alternatives considered and selected implementation —
- Dependency, resource, privilege and listener impact —
- Operator decision, scope and time where required —
- Configuration paths, sanitized change summary and recovery method —
- Verification, remaining uncertainty and retest trigger —

## Action history

Append rows for successes and failures. Keep old results when retrying.

| UTC | Phase and context | Action or reviewed change | Result and evidence | Failure remedy or next step |
| --- | --- | --- | --- | --- |
| | | | | |

## Checkpoint and continuation

- Last verified phase, time, target identity, root and ESP identifiers —
- Installed package/version inventory path, foreign build revisions, service inventory and relevant upstream changes —
- Open deferrals, prerequisites, owners and related evaluation IDs —
- Instruction export or retrieval method and revision —
- First safe action after reboot or interruption, recovery console path —
- Handoff records checked for secrets, permissions, readability and persistence —
