# Resource and service budget

## Required policy

Keep the guest responsive while the host is busy. Enable only units justified by boot, console, time, network, name resolution, scoped SSH access, any required filtering and XRDP availability. Prefer existing systemd services and procps-ng diagnostics. An idle XRDP listener is distinct from a running graphical session. Review both system and user activation, including sockets and timers.

Measure after boot stabilization for at least five minutes with updates finished, containers and engine stopped, no XRDP login, no browser, builds or active agent workload. Use an operator-run sampler or a quiet measurement interval. Document any unavoidable observer overhead and repeat contaminated samples.

| Advisory target | Interpretation |
| --- | --- |
| MemAvailable ≥ 4 GiB on 6 GiB | Record minimum and mean. Investigate dips. |
| Aggregate idle-workload CPU < 5% | Average over all vCPUs for the whole interval. |
| Baseline used disk ≤ 15 GiB preferred | Separate project files, browser caches and optional images. Also record total usage. |
| Usable interactive desktop | Confirm terminal and i3 responsiveness during ordinary work. |
| One browser worker | Require cleanup of all test processes. |
| Stopped idle engine | Any persistent exception needs specific operator agreement. |

[Resource evaluations](../evals/resources.md) require measurement, explanation and disposition. Investigate misses and record trade-offs. Ask for operator acceptance if achieving a target would sacrifice required functionality. Never omit a required capability to improve the numbers. An approved persistent service needs a separate measured profile and declared limits.

## Optional and excluded

Only after demonstrated memory pressure consider small compressed RAM swap, preferably via zram-generator. Record pressure evidence, size, algorithm, activation and before/after behavior. No fixed swap, hibernation, heavy monitoring daemon or speculative performance tuning by default. Host shares, quota, temperature, power and scheduler behavior cannot be inferred reliably here. Request external measurements only if the operator wants them.
