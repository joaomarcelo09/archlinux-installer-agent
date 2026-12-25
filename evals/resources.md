# Resource acceptance

Both checks are **required** on the booted guest. Use [resource policy](../specs/resources.md) for advisory thresholds. Finish functional work, log out of XRDP, stop temporary containers and browsers, and let updates and boot activity settle. Pause active agents. Record the observer and conditions. No root benchmark or host measurement is required.

## RES-01 · Capacity and idle sample

Compare `lscpu`, `free -b`, `/proc/meminfo`, `lsblk -b` and actual mounts with 4 vCPUs, 6144 MiB configured RAM and 50 GiB virtual disk. Explain kernel-reserved memory versus configured memory and resolve any real sizing discrepancy with the operator.

1. Use a quiet console. Take timestamped samples of `MemAvailable` from `/proc/meminfo` and the aggregate first `cpu` line of `/proc/stat` every 10 seconds, including both endpoints, for at least 300 elapsed seconds. A minimal read-only example follows. Redirect only to a private temporary file if needed.
2. Convert MemAvailable from KiB to GiB by dividing by 1,048,576. Report minimum and mean against 4 GiB. For CPU sum user, nice, system, idle, iowait, irq, softirq and steal counters, excluding already counted guest fields. Use first-to-last deltas. Report `100 × (Δtotal − Δidle − Δiowait) / Δtotal` against 5%, noting steal and iowait separately. The aggregate already covers all vCPUs.
3. Use `df -B1 / /boot` and the mount tree to report actual used bytes on distinct installed filesystems once. Measure any excluded project files, browser caches and optional image data with non-overlapping allocated sizes, for example `du -x -B1 -s`. Prefer measuring before adding them. Report total and adjusted GiB against 15 GiB, naming any estimation limits. Record swap and zram state.

```sh
for i in $(seq 0 30); do
    date -u +%s
    awk '/^MemAvailable:/ {print $2}' /proc/meminfo
    head -n 1 /proc/stat
    if [ "$i" -lt 30 ]; then sleep 10; fi
done
```

**Pass** with correct or explicitly reconciled capacity, a valid quiet interval, commands, actual values, comparison and disposition for each miss. Repeat if interrupted or counters reset. Investigate shortfalls, record trade-offs and get acceptance for unresolved conflicts with required functionality. No automatic failure for an explained advisory miss. Delete temporary samples after retaining the necessary sanitized evidence.

## RES-02 · Inventory and idle behavior

Requires completed test cleanup and the [package plan](../specs/packages.md). Compare `pacman -Q`, `pacman -Qqe` and `pacman -Qm` with intended packages, explicit selections, foreign builds and justified dependencies. Review system and user service, socket and timer inventories, `loginctl`, process names and listeners. Check the absence of idle Xorg sessions, browser or driver remnants and running engines without calling a socket-activating client.

**Pass** when versions and exceptions are accounted for, no unnecessary services or graphical session remain, the engine is stopped unless explicitly agreed, and the one-worker browser and desktop usability observations are recorded. Record package and service inventory paths, idle process summary, optional service agreement and any zram rationale. Investigate unexpected activation or dependencies before changing anything. Retest after cleanup. Inspection itself leaves no temporary resources.
