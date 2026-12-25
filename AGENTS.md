# Agent contract

First identify the task. For repository authoring, edit and review instructions only. Never interpret a checkout, a documentation request or a previous report as authorization to install. For an explicitly requested guest installation, follow this contract.

## Read before changing the guest

1. Read [README](README.md), then [system](specs/system.md), [security](specs/security.md), [networking](specs/networking.md), [packages](specs/packages.md), [desktop](specs/desktop.md), [development](specs/development.md) and [resources](specs/resources.md).
2. Read [installation](workflow/installation.md), [checkpoints](workflow/checkpoints.md) and [recovery](workflow/recovery.md). Determine the current context and last verified phase.
3. Read the [catalog and all linked evaluations](evals/README.md). Review the [plan](templates/installation-plan.md), [decisions](templates/decisions.md) and [report](templates/evaluation-report.md). On resume reconcile them with live observations. If requirements conflict, stop and resolve the conflict with the operator.

## Operating rules

- Work only inside the confirmed VM. First inspect virtualization, live versus installed root, firmware, devices, signatures, mounts, capacity, free space, memory, networking and time. Never infer permission from a hostname or disk size. Stop on physical-host indicators, ambiguity, unexpected storage or any existing installation. Use recovery for a recognized resume.
- Present a concise plan. **Wait for explicit confirmation of the exact destination and destructive operations** before partitioning, formatting or any destructive storage change. Recheck immediately before acting. Changed observations or scope invalidate approval. Never touch unrelated devices.
- Never request host access, mount shares, change hypervisor or host settings, manage snapshots or run host probes. Operator observations are evidence only. Obtain the external boundary confirmation before autonomous privileged work. Instructions provide no containment.
- Required outcomes bind. Prefer the stated defaults. For unavailable defaults, document an equivalent, its provenance and how to prove equivalence. Get approval where specified, for new exposure or privilege, and for every optional feature. If no equivalent exists, report a blocker. Never silently waive a requirement.
- Check current Arch guidance, package metadata and upstream docs before choosing commands. Keep package signatures enforced and avoid partial upgrades. Inspect third-party sources before execution.
- Restrict live root and chroot administration to installation needs. Run normal applications, Git, builds including AUR, development agents and tests as non-root. Use explicit `sudo -n` for guest administration from `agent`. Never ask an agent for an administrator password. The dedicated passwordless grant gives effective guest-root access.
- The operator enters login credentials privately. Never generate, capture or copy passwords, hashes, tokens, private keys, authentication files or live session state into records or the new environment. Only install the operator-supplied public key for SSH. Never bootstrap an agent.
- Record context, actions, package versions, failures, decisions, changes and sanitized evidence locally as work proceeds. Never publish or push reports. Check outcomes before advancing. Package presence alone cannot prove functionality.

## Phase order

| Phase | Gate |
| --- | --- |
| 0 · Preflight | Verify live guest and record observations. Leave disk approval pending. |
| 1 · Plan | Resolve actual packages and choices. Obtain scoped storage approval and finish PRE-02. |
| 2 · Base | Prepare only approved storage. Verify installed boot chain and root, identity and persistent network configuration. |
| 3 · Configuration | Prepare services, access, desktop and tools. Verify offline work and list specific first-boot deferrals. |
| 4 · Handoff | Persist and reread non-secret records and continuation instructions. **Stop. Only the operator changes boot order or media and reboots.** |
| 5 · Post-boot | Prove installed root, finish deferrals, test real logins and workloads, clean up and measure idle. |
| 6 · Delivery | Complete DOC-01 and counts, disclose residual risks, limits and remaining actions. Recommend an operator snapshot only after acceptance. |

On failure stop dependent work, preserve evidence and follow recovery. A blocked run may produce an interim report. Only every required evaluation passing, including operator confirmations, permits acceptance. Report all other installations as **partially validated**.
