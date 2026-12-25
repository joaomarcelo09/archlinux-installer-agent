# Recovery without reinstalling

Stop the failed operation and report the observed error, context, last good checkpoint and affected tests. Preserve sanitized evidence. Use the operator's SPICE console if access is lost. Never format, repartition or reinstall as a retry mechanism.

| Observation | Next safe action |
| --- | --- |
| Unexpected hardware, filesystem or ambiguous guest | Stop writes. Compare fresh inventory with the operator and saved identifiers. Do not infer permission to erase. |
| Interrupted storage step or missing checkpoint | Inspect read-only. Reconstruct completed actions and compare with the approved plan. Resolve unknowns before continuing. Any new destructive proposal returns to phase 1 with fresh explicit approval. |
| Package, keyring or mirror failure | Check clock, DNS, HTTPS, official news and keyring guidance. Resume with a consistent full upgrade and signatures enforced. Check incomplete hooks and boot artifacts. |
| Boot fails or ISO boots again | Stop and report. Operator checks media and boot priority via SPICE. If needed, operator starts validated ISO recovery. Identify installed partitions by saved IDs, inspect read-only first and verify root and ESP before any approved repair. |
| SSH or XRDP fails | Stop remote changes and report. Use local console to review account state, effective policy, filtering, unit errors, certificate access, session hook and Xorg compatibility. Never enable password SSH, remote root or a public listener to get in. |
| User tool or service fails | Reproduce narrowly in its real context. Check ownership, dependency versions, session and activation. Restore only the relevant known-good configuration if needed. |

For boot repair, mount only the confirmed installed tree and its ESP in the correct relationship. Use a target chroot for necessary repairs. Reconcile fstab, kernel, initramfs, root argument and EFI entry. Rerun SYS-01 and phase 4. The operator reboots. Prove SYS-02 again.

Keep useful backups private on the guest, outside deliverables. Compare existing state before editing, avoid duplicate rules or entries, and preserve working access. On successful installed boot resume phase 5, never phase 2. If records are missing, recover the trusted instructions and mark unprovable checks pending. Retain failure history and invalidate results affected by a repair. Retest and update the report before claiming success.
