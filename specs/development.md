# Development and local browser tests

## Required user workflow

As `agent`, run the [baseline tools](packages.md) without elevation or password prompts. Keep repositories, configuration, builds, caches and project dependencies user-writable. Prefer Neovim, tmux, Node.js with npm and Python with project-local virtual environments. Never populate Git identity, tokens or personal settings without operator input. A local Git test needs no commit.

## Required Docker-compatible workflow

Prefer rootless Docker. Check the actual package file list for setup helpers. Verify user namespaces, functional newuidmap and newgidmap, at least 65,536 non-overlapping subordinate IDs of each kind assigned to agent, rootless networking, suitable storage and a real user session with a private runtime directory. Resolve any third-party components under [package policy](packages.md).

Configure and validate the client context against the intended guest user socket and daemon identity. Record how to start and stop the engine and any activating socket on demand. Check for auto-enablement after setup. Do not enable lingering or a persistent engine unless an agreed service requires it.

Rootless Podman requires operator approval and demonstrated compatibility with the intended commands. If rootful Docker is essential, obtain approval, explain the need, document explicit elevation for engine operations and keep ordinary work unprivileged. Avoid the docker group and host sockets. Publish services on loopback only.

## Required browser workflow

Install [Firefox](https://archlinux.org/packages/extra/x86_64/firefox/) from official repositories. Prefer native [geckodriver](https://archlinux.org/packages/extra/x86_64/geckodriver/) with WebDriver. After boot, resolve compatible versions, create a local Python venv, install a reviewed Selenium client there and point its Firefox service explicitly at the installed driver and browser. Avoid automatic browser downloads. Use a fresh disposable profile per run, local control endpoints and one headless worker by default. Follow the [fixture and interaction procedure](../evals/browser.md).

Playwright's Firefox build differs from stock Firefox. Confirm current supported platforms and dependencies before considering it on Arch, which is outside the usual supported Linux targets. Prefer the native path if compatibility is unclear. An approved separate test environment can supplement guest evidence but cannot replace required guest Firefox checks.

## Optional and excluded

Add Rust, Go, Java, .NET, frameworks, databases, TypeScript compiler or extra toolchains only for a requested project. Chromium or a bundled browser is optional for a specific protocol need. No Chrome solely for automation, personal browser data, persistent debug ports, global project packages, Kubernetes, preloaded databases or images beyond validation. No integration with a coding agent.

Verify DEV-01, DEV-02, WEB-01, WEB-02 and SEC-02. Consult [Docker rootless mode](https://docs.docker.com/engine/security/rootless/), [operating tips](https://docs.docker.com/engine/security/rootless/tips/), [Firefox WebDriver](https://firefox-source-docs.mozilla.org/testing/geckodriver/) and [Playwright browsers](https://playwright.dev/docs/browsers).
