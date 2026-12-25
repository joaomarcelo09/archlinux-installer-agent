# Preflight

Both checks are required in the **live ISO**. Use a validated official shell, the reviewed instructions and the operator's VM inventory. Read-only inspection only, with no test files or cleanup. Record summaries in the [plan](../templates/installation-plan.md).

## PRE-01 · Guest and source identity

Compare operator confirmation with `systemd-detect-virt`, `uname -m`, live OS release, `findmnt /`, installation media mounts and live boot indicators. Inspect `lscpu`, `free -h`, `df -h`, `ip -br link`, device drivers, `lsblk -o NAME,PATH,TYPE,SIZE,MODEL,SERIAL,TRAN,RO,FSTYPE,MOUNTPOINTS`, `findmnt` and read-only signature information. Distinguish optical media, live overlay, loop devices and writable disks.

**Pass** when evidence identifies the intended x86_64 VM, live ISO and expected virtual devices, with a single unambiguous intended blank destination, no unexpected storage or host indicators and all discrepancies explained. Record virtualization, media, capacities, disk tree, mount summary, NIC and operator correlation. On ambiguity, existing data or host indicators stop and use [recovery](../workflow/recovery.md).

## PRE-02 · Installation readiness and permission

Requires PRE-01. Check UEFI via `/sys/firmware/efi`, variable access and boot policy compatibility. Check destination read-only flags, availability, signatures, mounts and capacity without a write test. Inspect routes, address, `timedatectl`, DNS resolution and a successful verified HTTPS fetch of current official repository metadata from the selected mirror. Verify the live environment can perform the planned work.

Record mode, observed readiness, free space, clock, DNS and mirror result in phase 0. Keep this test pending until phase 1. Present the exact [storage plan](../workflow/checkpoints.md) and record operator approval, time and scope.

**Pass** only with confirmed UEFI viability, available writable destination, valid time, working DNS and package access, and explicit approval matching a fresh identity check. Resolve discrepancies or missing consent before writes. Never bypass signature or certificate checks.
