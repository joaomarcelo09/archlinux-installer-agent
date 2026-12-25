# Package and service policy

Select the smallest set that implements every required capability. Names are candidates to resolve at installation time. A package name may change without changing the acceptance test. Prefer official repositories. Record selected provider, source, version, dependency reasons and relevant upstream changes.

| Required capability | Preferred packages or provider | Verification |
| --- | --- | --- |
| Boot, filesystem, clock, console | base, linux, mkinitcpio, systemd, e2fsprogs, device-specific firmware as justified | SYS-01, SYS-02, SYS-04 |
| Elevation, wired network and SSH | sudo, systemd networking, openssh, nftables when filtering is needed | SYS-03–05, SEC-01–03 |
| Xorg and remote desktop | xorg-server, xorg-xauth, xrdp, xorgxrdp, D-Bus provider, startup helpers as required | DESK-01, DESK-02 |
| Session and fonts | i3-wm, i3status, dmenu, alacritty, ttf-dejavu | DESK-01 |
| Project tools | git, curl, ca-certificates, tar, gzip, unzip, neovim, tmux, base-devel, ripgrep, fd, jq, procps-ng, util-linux, coreutils | DEV-01 |
| Runtimes | nodejs, npm, python with venv support | DEV-01 |
| Local service containers | docker and verified rootless prerequisites, user namespace mapping tools and networking helper | DEV-02 |
| Browser and automation | official firefox, geckodriver and a project-local client | WEB-01, WEB-02 |

Use live media tooling for installation-only tasks where sufficient. Do not install every candidate blindly. Confirm actual package files and provider coverage, especially rootless helpers and XRDP dependencies.

## Resolution and maintenance

1. Review Arch news, current official metadata, package files and the proposed transaction including dependency closure and disk cost. Use a consistent repository state and complete system upgrades. Never refresh databases for a partial upgrade, mix incompatible snapshots or disable signature checks. Investigate time, keyring and mirror problems.
2. For necessary AUR builds inspect the full source tree, PKGBUILD, install scripts, patches, source provenance, integrity checks and recursive dependencies **before** executing build tooling. Resolve questionable sources or missing integrity assurance first. Build as an unprivileged user, preferably a temporary builder without sudo. Elevate separately for reviewed dependencies and package installation. Record build revision, version and review. Remove temporary build state when safe.
3. Inventory installed versions, explicit and foreign packages, system and user units, sockets and timers. Explain dependencies resembling exclusions. Never remove libraries blindly. Reconcile with [resources](resources.md), SYS-05 and RES-02.

## Optional and excluded

Project-specific languages, frameworks, databases, additional browsers and tools require opt-in. Exclude unnecessary sound stacks, printing, Bluetooth, Wi-Fi management, physical GPU drivers, office software, media players, games, desktop suites and effects, redundant package managers, global project dependencies and unused servers. Keep necessary transitive libraries and explain them. No agent packages, image building or bootstrap helpers.

Check [pacman](https://wiki.archlinux.org/title/Pacman), [signature policy](https://man.archlinux.org/man/pacman.conf.5.en), [maintenance](https://wiki.archlinux.org/title/System_maintenance), [AUR](https://wiki.archlinux.org/title/Arch_User_Repository), [makepkg](https://man.archlinux.org/man/makepkg.8.en) and the [package index](https://archlinux.org/packages/).
