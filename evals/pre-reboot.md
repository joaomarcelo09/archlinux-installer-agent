# SYS-01 · Installed storage and boot chain

**Required · Mounted target and target chroot, phases 2 and 3.** Requires both PRE passes, installed base, mounted filesystems and completed boot configuration. Use read-only checks. Leave mounts for the handoff procedure.

1. From the live system use `lsblk -f`, partition type and size information, `blkid` and `findmnt` for the exact root and boot mountpoints. Confirm the ESP is a separate actual mount on the approved parent. Match the approved GPT, FAT32 ESP and ext4 root layout or documented approved equivalent.
2. Compare the installed fstab with those identifiers and actual target mounts. Check syntax and resolution in the target context, for example with `findmnt --verify`. Investigate duplicate, unstable, missing or live-only sources. Confirm no unintended swap or resume device.
3. Check installed kernel package version and modules, actual nonempty kernel and initramfs files, and initramfs contents or built-in support for the root device and filesystem. Inspect the ESP with the target path specified for `bootctl` or the selected loader's equivalent. Verify EFI binary, usable firmware entry or fallback path, selected entry, paths relative to the correct partition and exact root identifier in the boot options.
4. Repeat after final package changes, outside any temporary chroot mounts. Check ESP free space. Never report a live kernel or firmware's current ISO entry as the target boot.

**UEFI caveat.** In a PID namespace, such as the default non-systemd mode of [arch-chroot](https://man.archlinux.org/man/arch-chroot.8.en), [bootctl may skip firmware variable updates](https://wiki.archlinux.org/title/systemd-boot). Verify the guest firmware entry independently from the live shell or confirm the intended fallback EFI path on the target ESP. A successful file copy alone does not establish bootability.

**Pass** when all references resolve to the approved installed system and the whole intended path is coherent. Record disk tree, identifiers, fstab comparison, boot path, kernel and initramfs checks, warnings resolved and loader selection. A mismatch blocks handoff. Review mounts and repair only the affected target configuration, regenerate affected artifacts if needed and retest. Actual startup is SYS-02.
