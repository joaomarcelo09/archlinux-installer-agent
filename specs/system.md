# System, boot and identity

## Reference environment

These values guide identification. Record discrepancies and resolve uncertainty with the operator. Guest observations cannot prove host settings.

| Boundary | Expected |
| --- | --- |
| Operator-managed host | Arch Linux, x86_64 CPU with hardware virtualization, QEMU/KVM, libvirt and Virt-Manager |
| Host policy | CPU shares 256, no hard quota intended, host-passthrough CPU, local SPICE recovery |
| Guest | archlinux-agent, x86_64, UEFI, 4 vCPUs, 6144 MiB RAM |
| Storage and network | 50 GiB VirtIO disk backed by QCOW2, VirtIO wired NIC on libvirt default NAT |
| Entry | Validated official Arch live shell, later an installed text login |

Detect actual device names, identifiers and addresses. The backing file type, host scheduler and physical topology may be invisible. Never rely on them to select a disk.

## Required outcomes and defaults

- Boot a current official Arch userspace and maintained official kernel independently of the ISO. Prefer `base`, `linux`, `mkinitcpio`, `e2fsprogs` and the systemd-provided systemd-boot. Choose firmware from guest device and kernel evidence. Explain relevant missing-firmware warnings.
- Default to GPT, an approximately 1 GiB FAT32 EFI System Partition (ESP) at `/boot` and ext4 on the remaining space at `/`. Persist stable UUID or PARTUUID references. Compare actual mounts, fstab, boot entry root argument and files on the ESP. The kernel and initramfs must be readable by the loader and support VirtIO and the root filesystem.
- Check UEFI variable access, Secure Boot state and the intended firmware boot path. Resolve incompatibility before storage changes. Keep an accessible console login and a viable EFI startup path. A different maintained UEFI loader needs explicit justification, a recorded plan and equivalent verification.
- Default hostname `archlinux-agent`, locale `en_US.UTF-8`, timezone `America/Sao_Paulo`. Confirm deviations. Generate the locale and persist time synchronization. Preserve text-mode SPICE recovery.
- Create exactly one everyday login, `agent`, nonzero UID, normal login shell and home `/home/agent`. Give it writable workspaces, caches and configuration. Allow required service accounts. Follow [security](security.md) for sudo and independent login authentication.

## Optional and excluded

A pressure test may justify a documented zram device under [resources](resources.md). No default fixed swap partition, hibernation, alternate everyday operator, host-specific microcode or physical-device support inferred solely from the host.

Verify with PRE-01, PRE-02, SYS-01 through SYS-05 and RES-01. Consult the [installation guide](https://wiki.archlinux.org/title/Installation_guide), [pacstrap](https://man.archlinux.org/man/pacstrap.8.en), [genfstab](https://man.archlinux.org/man/genfstab.8.en), [systemd-boot](https://wiki.archlinux.org/title/Systemd-boot) and [bootctl](https://man.archlinux.org/man/bootctl.1.en).
