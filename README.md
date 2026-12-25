# Arch Agent OS

Installation knowledge repository · PRD v1.1 · Proposed

Use this repository to guide an installation agent from an official Arch Linux live shell to a persistent, minimal x86_64 development VM. The result should support SSH, an on-demand i3 desktop through Remmina, local containers and Firefox tests. The specifications define outcomes. The agent chooses current commands after inspecting the guest.

**Creating, cloning or reading these files installs nothing.** Installation is a separate task that requires an explicit operator request inside the intended VM and approval of a particular disk plan. There is no custom ISO, unattended installer or VM manager here.

Repository address for maintainers — `git@github.com:joaomarcelo09/archlinux-installer-agent.git`. For installation, supply a reviewed checkout or clean export at a known revision. Never transfer a host private key, forward a host agent or mount a host directory to get the instructions into the VM.

## Before starting

- Prepare the guest and boot a validated official Arch ISO. Keep its SPICE console available. Compare the reference configuration in [system](specs/system.md) with the actual VM.
- Provide guest internet access, a way to review plans, a dedicated SSH **public** key and a host SSH client with Remmina. Be available to enter a new guest password privately.
- Set up any installation agent independently. This repository never provisions or authenticates coding agents, JG Team or MCP servers. Access may need to be arranged again after reboot.
- Read the [trust boundary](specs/security.md). The shared account can become guest root without a password. Confirm the absence of host integration and personal secrets before autonomous administration. NAT alone does not protect host or LAN services.

## Hand off in two stages

**In the live VM**, give the agent this instruction.

> Read AGENTS.md and the linked requirements. Start phase 0 for my Arch development VM. Show me the guest evidence, exact disk and plan. Wait for my explicit storage approval. Stop again before reboot.

Review the plan, resolve discrepancies, supply the public key and enter the login password interactively when prompted. Decide any requested exceptions. At handoff, record the evidence location, revision and root identifier. You control ISO removal or boot priority and reboot.

**After booting the installed guest**, log in through SPICE as `agent`. Use the same reviewed instructions and the saved handoff. Resume with the following request.

> Resume at phase 5 from the saved checkpoint. Verify the installed root before any changes. Complete deferred configuration and run the evaluations. Never repeat disk preparation.

Participate in the SSH, Remmina, disconnect and boundary checks. Review the [report](templates/evaluation-report.md). Only **19 required passes** yield acceptance. Until then, the system is partially validated. After acceptance, consider a host-managed clean snapshot before adding projects or personal credentials.

## Find the next instruction

| Need | Start here |
| --- | --- |
| Agent obligations and reading order | [AGENTS.md](AGENTS.md) |
| Phases, approvals and restart points | [Installation](workflow/installation.md) · [Checkpoints](workflow/checkpoints.md) · [Recovery](workflow/recovery.md) |
| Acceptance criteria and evidence | [Evaluation catalog](evals/README.md) |
| Local working records | [Plan](templates/installation-plan.md) · [Decisions](templates/decisions.md) · [Report](templates/evaluation-report.md) |

Rolling releases change. Preserve the revision, date, package versions, decisions and observed results for each installation. Keep all run records private and outside version control.
