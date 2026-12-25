# Installation sequence

Follow [AGENTS.md](../AGENTS.md) and record each [checkpoint](checkpoints.md). On a restart, identify context and read [recovery](recovery.md) before selecting a phase. Steps describe outcomes. Resolve commands from the current references in each spec.

| Context | How to distinguish it | Valid work |
| --- | --- | --- |
| Live ISO | Boot media and live root verified, normally an overlay | Inventory, plan, approved disk work and target mounting |
| Mounted target | Under a verified mount root such as `/mnt` | Check the target tree and ESP, install packages into that root, inspect persistent files |
| Target chroot | Path `/` maps to the mounted target, kernel still belongs to ISO | Configure installed files, users, packages and unit enablement offline |
| Installed guest | Independent boot, expected root identifier, actual system and user managers | Run services and user sessions, test and measure |

Check mounts before writes. Never treat a live package, live resolver, chroot kernel version or enabled unit as runtime evidence for the installation.

## 0 · Preflight

Read everything in the contract. Perform [preflight](../evals/preflight.md) without disk writes. Compare inventory with the operator's VM description and check the external boundary. Record PRE-01 and the technical portion of PRE-02. Stop on unexplained devices, ambiguous identity or existing data. Continue to planning with approval pending only.

## 1 · Plan

Fill the [plan](../templates/installation-plan.md) with observed device identity, proposed changes and irreversible consequences. Resolve candidate packages, trust, capacity, access path and defaults. Present the short plan and obtain [scoped approval](checkpoints.md). Complete PRE-02 before any destructive work.

## 2 · Base installation

Recheck device identity and current state before each approved storage step. Prepare only the approved layout, mount root and then ESP under it, and verify both before installing. Install the minimal official package set directly into the target. Generate and review stable mount records once, replacing duplicate entries if resuming a reviewed edit.

Configure locale, hostname, timezone, time sync, agent account, sudo policy, console login and wired networking. Arrange private password entry. Verify the resolver arrangement outside the chroot. Generate the appropriate initramfs and install the UEFI loader and entry against the mounted ESP. Run [SYS-01](../evals/pre-reboot.md) and inspect target account, mounts and network files.

## 3 · Configuration

Prepare SSH public-key access, guest filtering, XRDP, i3, development packages and Firefox. Configure offline enablement for the target only. Inspect AUR inputs before building as a regular user. Defer work requiring a real user manager, unavailable unprivileged build context or operator input explicitly. Leave unverified access paths closed. Record prerequisite, owner, next action and affected tests for each deferral.

Check target policy syntax, ownership, package inventory and intended units. Verify that agent has a usable shell, the operator has set its password privately, the account is unlocked and the text console is configured. Never print password hashes. Missing SSH keys can wait with SSH disabled. Boot or local login prerequisites cannot be deferred. Recheck SYS-01 after updates and after exiting chroot. Runtime tests await phase 5.

## 4 · Handoff and mandatory stop

Follow the [handoff checklist](checkpoints.md). Persist sanitized records and instructions, verify readability, leave the chroot, sync and safely release target mounts when no longer needed. Report the continuation path and stop. The operator controls boot media and reboot. Never copy a live home or agent session.

## 5 · Post-boot evaluation

1. From SPICE verify [SYS-02](../evals/post-boot.md) before changing anything. Reconfirm the external boundary before autonomous administration. Test local identity, elevation, time and network. Reconcile deferrals with the plan. Finish user-session work as agent, using explicit elevation only for administration. If changes require another boot, recheck the boot chain, repeat the operator handoff and rerun affected checks.
2. Check service health and [access controls](../evals/security.md) before use. Test the operator's SSH path and [real desktop](../evals/remote-desktop.md). Run headed WEB-01 during the session. Finish reconnect testing and log out.
3. Complete [development tests](../evals/development.md) and [headless WEB-02](../evals/browser.md). Observe listener scope while active and after cleanup. Finish remaining SYS and SEC checks. Repeat affected tests after fixes.
4. Leave a quiet guest for [resource measurements](../evals/resources.md). If a dependency is blocked, run independent safe checks and record the rest accurately.

## 6 · Delivery

Reconcile [decisions](../templates/decisions.md), versions, exceptions, evidence and outstanding actions. Complete [DOC-01](../evals/README.md) and the [report](../templates/evaluation-report.md). Communicate status and residual risks privately. Only after acceptance recommend an operator-managed clean snapshot before adding personal credentials or projects.
