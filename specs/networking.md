# Network and remote access

## Required connectivity

Use a single persistent wired DHCP stack matched to the observed VirtIO NIC. Prefer `systemd-networkd`, `systemd-resolved` and `systemd-timesyncd` from systemd. Verify the resolver link or equivalent integration in the installed filesystem after leaving the chroot. Check fresh boot address, routes, DNS, clock synchronization, official mirrors and development registries. No hardcoded IPs or competing network managers.

## Required access and preferred scope

| Endpoint | Policy |
| --- | --- |
| OpenSSH | Only the intended operator path to the guest. Restrict inbound SSH to the confirmed operator source using guest filtering where needed. Cover IPv4 and IPv6. No public exposure. |
| XRDP and session manager | Default RDP on guest loopback only. Keep the manager on a local socket or loopback. Require authenticated login for agent and deny root. |
| Browser, development tools and containers | Local sockets or explicit loopback binds, including published container ports. Close temporary listeners after use. Broader access requires an approved, scoped exception. |

Prefer `openssh`. Provision the dedicated public key with correct ownership and restrictive SSH directory and file permissions. Enable login only when key and access controls are ready. Require effective `PubkeyAuthentication yes`, `AuthenticationMethods publickey`, `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `PermitEmptyPasswords no`, `PermitRootLogin no` and restrict logins to `agent`. Disable agent and X11 forwarding. Check includes and Match rules. Keep console access during changes.

For tunneled RDP, allow local TCP forwarding limited to the exact loopback destination, for example `AllowTcpForwarding local` with `PermitOpen 127.0.0.1:3389`. Do not disable all forwarding on this route. Use the actual configured port. Validate syntax and scope before activation.

The operator verifies the SSH host fingerprint using SPICE and opens a host-local tunnel. An illustrative client invocation follows, with the dedicated identity selected by the operator and the actual guest address substituted for GUEST.

```sh
ssh -a -N -o ExitOnForwardFailure=yes -L 127.0.0.1:13389:127.0.0.1:3389 agent@GUEST
```

The operator connects Remmina to `127.0.0.1:13389`, verifies the RDP server identity and authenticates privately. Close the tunnel after use. These are operator actions. Never request host control.

## Optional and excluded

Direct RDP requires explicit operator selection, an appropriate protected transport and a persistent guest firewall allowing only the agreed source on the observed NAT interface. Establish filtering before exposure and verify it after boot. Do not bind publicly or assume NAT prevents guest access to host or LAN services. No extra network manager or persistent debugging service.

Verify with SYS-04, SYS-05, DESK-01, SEC-01 and SEC-02. Consult [networkd](https://man.archlinux.org/man/systemd.network.5.en), [resolved](https://man.archlinux.org/man/systemd-resolved.8.en), [Arch OpenSSH](https://wiki.archlinux.org/title/OpenSSH) and [sshd_config](https://man.openbsd.org/sshd_config).
