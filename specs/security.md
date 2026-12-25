# Shared identity and trust boundary

## Required

Treat the VM as disposable and untrusted from the host. Anyone running code as `agent` can read the shared account's data and acquire full guest root. Neither user conventions nor rootless containers isolate a coding agent from this account.

Before autonomous administration, obtain and record operator confirmation that there are no host filesystem shares, physical-device passthrough, forwarded host SSH agent, host Docker socket or personal secrets. Include shared folders and redirected drives. Check what the guest can observe separately. Flag unknowns, including host/LAN reachability through NAT. Host network policy is the operator's responsibility. Reconfirm before routine autonomous use and after integration changes. Pause autonomous privileged work on missing or negative confirmation.

## Preferred implementation of mandatory privileges

Use the official `sudo` package. Ensure the active sudoers file includes a dedicated root-owned, mode 0440 drop-in such as `/etc/sudoers.d/agent`. The intended rule is

```sudoers
agent ALL=(ALL:ALL) NOPASSWD: ALL
```

Validate staged syntax, the complete active policy with `visudo -c`, and effective grants. Keep a recovery console available during edits. Do not grant passwordless access to a group or other accounts. Require explicit elevation for administrative work. A non-interactive failure is a configuration error to investigate through the console.

## Logins and evidence

- The operator privately sets a nonblank guest login password for local login and XRDP, using an interactive guest prompt without recording. Disable automatic login and remote root access. Keep the root account locked for login by default once console recovery via `agent` is verified.
- Use only the operator's dedicated public key for [SSH](networking.md). Keep SSH key material in its proper guest location, outside evidence. No private key transfer. Verify the server identity through SPICE before trusting it.
- Use private directories (0700) and records (0600). Collect allowlisted summaries, never entire logs, environment dumps, command histories, profiles, key bodies, passwords, tokens, hashes or session artifacts. Inspect manually before persistence. Ignore rules cannot redact files. No automatic publication.

## Optional and excluded

Add guest firewall tooling where required by [listener policy](networking.md). No privileged convenience groups, unrelated secret stores, agent provisioning or credential migration. No guarantee of host isolation or production hardening.

Verify with SYS-03 and SEC-01 through SEC-03. Check [Arch sudo](https://wiki.archlinux.org/title/Sudo), [sudoers](https://man.archlinux.org/man/sudoers.5.en) and [visudo](https://man.archlinux.org/man/visudo.8.en).
