# Access and boundary review

All three checks are **required** in the booted guest with operator participation. Keep SPICE available. Use local configuration and process inspection plus intended, authorized operator connections only. Never scan networks, try guessed credentials or copy authentication material. Keep only summarized findings.

## SEC-01 · Authenticated remote access

Requires the operator's dedicated key, private guest password, approved access path and confirmed server identity. Inspect SSH syntax with `sshd -t` and effective settings using `sshd -T` with connection-specific `-C` conditions for the actual source and both agent and root. Include Match blocks, allowed users, authentication methods and forwarding. Verify listener and guest filter scope before login. Check XRDP and PAM login policy, root exclusion and transport.

Have the operator complete a fresh key-authenticated SSH login as agent and confirm the effective account. Confirm the server offers only public-key authentication for that path using sanitized client observations, without entering a password. Verify the configured tunnel if selected. Have the operator authenticate through Remmina using the separate guest password and confirm the desktop identity.

**Pass** with both observed logins, key-only SSH, no password or keyboard-interactive SSH fallback, no remote root, no blank or automatic login and intended listener scope. Record effective policy summaries and operator confirmation. Close temporary sessions and tunnel after dependent tests. If policy or access fails, stop remote use and correct locally through SPICE.

## SEC-02 · Listener exposure

Requires an approved listener list. Inspect guest `ss -lntup`, local sockets and effective inbound filtering for both address families at rest, during RDP, during DEV-02 and WEB-02, and after cleanup. Associate endpoints with owners and purpose. Include SSH, RDP, session manager, browser and driver ports, development services and container publications. Check applicable forwarding rules as well as socket bindings.

**Pass** when actual scope matches [network policy](../specs/networking.md), the operator confirms the intended connection route, direct RDP if selected is guest-filtered to the approved source, temporary endpoints disappear and no unexpected externally reachable endpoint is observed. Record a sanitized endpoint and filter matrix, phases observed and limits of visibility. A guest-only view cannot prove external routing or host isolation. Close test listeners through their owning tests. Contain unexpected exposure, report it and retest before resuming.

## SEC-03 · Effective privilege and operator boundary

Requires SYS-03 evidence and the earlier [boundary confirmation](../specs/security.md). Review group membership, effective sudoers, guest mounts and device inventory, socket origin and presence of any forwarded SSH agent without dumping the environment. Check deliverables for accidental credentials. Distinguish private guest runtime sockets from host integrations. Ask the operator to reconfirm every external prerequisite and acknowledge NAT limitations and effective guest-root access.

**Pass** when only agent has the intended passwordless grant, no unnecessary privileged groups, shares, physical passthrough, host socket, host credential forwarding, personal secrets or installation secrets in deliverables are observed, and the operator confirms the external checklist. Record inspected categories, individual confirmations and remaining verification limits. No temporary data required. Missing confirmation blocks autonomous use. On exposure, stop and notify the operator privately, resolve the cause and repeat the review.
