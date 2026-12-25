# Installed system

All checks are **required** on the independently booted guest. Start with the phase 4 handoff and operator at SPICE. Use read-only inspection unless specified. No permanent test changes. Complete SYS-02 before administrative changes.

## SYS-02 · Independent boot and recovery console

Have the operator confirm ISO detachment or disk priority and a successful SPICE text login. Compare `findmnt /`, `findmnt /boot`, `lsblk -f`, running kernel, release and relevant root boot argument with SYS-01. Check hostname, active locale, generated locales, timezone, UEFI and console availability.

**Pass** when Arch boots the intended installed root and ESP with the expected kernel, persistent localization and accessible recovery console. Record identifiers, versions, settings and confirmation. Wrong root or failed boot stops work. Return to [recovery](../workflow/recovery.md).

## SYS-03 · Shared account and explicit elevation

Requires SYS-02, operator local login, and later successful remote logins from SEC-01. In a genuine agent session check `id`, `getent passwd agent`, home, shell, workspace, caches and tool configuration ownership. Create, read, modify and delete a uniquely named test file in each intended writable location. Cross-check DEV-01 for ordinary builds. Do not run the following as root.

```sh
sudo -k
sudo -n id -u
sudo -n visudo -c
sudo -k
```

Check each exit status, including cache invalidation. Review the entire loaded policy, aliases, groups, included files, effective permissions and the dedicated drop-in owner and mode. Cross-check SEC-03.

**Pass** with one everyday account named agent, UID above zero, expected home and working shell, authenticated local and remote access, unprivileged writes and development, output `0` without a prompt after invalidation, valid policy and only the intended passwordless grant. Record UID, paths, results and confirmations. Remove only test files. On failure preserve console access, repair scoped ownership or policy through an authorized administrator and retest.

## SYS-04 · Persistent connectivity and time

After fresh boot without manual network setup, inspect link driver, DHCP lease, address, route, resolver and synchronization via `networkctl`, `ip route`, `resolvectl` and `timedatectl` or equivalents. Resolve and fetch public metadata over verified HTTPS from an official Arch mirror and the selected development registries, including npm and PyPI. No credentials or browser required.

**Pass** with one working stack, automatic lease, route, DNS, valid clock, synchronized time and successful HTTPS responses. Record interface, resolver path, synchronization source and response summaries. Investigate DHCP, resolver integration, clock and certificates separately on failure. No cleanup.

## SYS-05 · Service health

After configuration deferrals, compare `systemctl --failed`, enabled unit files, running services, timers and sockets with the plan. Repeat relevant checks using `systemctl --user` in the actual agent login. Review service-specific status and sanitized failure causes. Correlate required network, time, filtering, SSH and XRDP functions with SYS-04, SEC-01 and DESK-01.

**Pass** when required functions work, intended activation survives boot where required, and failed or unexpected units have been investigated and resolved or justified without impairing requirements. Record units, activation, evidence references and dispositions. Diagnose dependencies and targeted diagnostics before changing units. No cleanup.
