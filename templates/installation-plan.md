# Installation plan · pending review

Copy privately for one guest and run. Never prefill a device from the reference configuration. Keep approvals as dated summaries without credentials.

| Identification | Observation |
| --- | --- |
| Run ID, UTC time, instruction revision and source | |
| Operator-confirmed VM, architecture and virtualization evidence | |
| Current context, live root and validated ISO evidence | |
| UEFI, boot policy, console and recovery path | |
| vCPUs, memory, disk capacity and free space | |
| All disks, signatures, mounts and anything unexpected | |
| NIC, address scope, route, DHCP, DNS, clock, mirror HTTPS | |
| Discrepancies and resolution, PRE-01 outcome | |
| External prerequisites confirmed individually, timestamp and limits | |

## Proposed changes

| Decision | Selection and justification |
| --- | --- |
| Exact destination path, parent, model, size, stable ID or corroborating evidence | |
| Current contents, all other devices excluded, irreversible data loss | |
| Ordered destructive actions and expected state after each | |
| Partition sizes, types, formats, mounts and identifier strategy | |
| Kernel, firmware rationale, initramfs and EFI path | |
| Hostname, locale, timezone, time and network services | |
| Agent home, login shell, private password step, key readiness and sudo scope | |
| SSH, RDP route, filter scope, session startup and desktop bindings | |
| Required packages, resolved sources, dependencies and estimated space | |
| AUR review, unprivileged builder and unavailable components | |
| Developer tools, container privilege model and browser path | |
| Idle services, exclusions, optional features and approved exceptions | |
| Validation order, deferrals, owners and recovery plan | |
| Persistent evidence path and continuation revision | |

## Operator decision

- Exact plan and disk presented, UTC time —
- Explicit confirmation of destination and operations, or pending —
- Other approved choices and boundary acknowledgement —
- Last fresh comparison with device inventory —
- PRE-02 outcome and next authorized action —

Stop before any destructive step while scope, identity or approval is unresolved. Record actual changes separately in [decisions](decisions.md).
