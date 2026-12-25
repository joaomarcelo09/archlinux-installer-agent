# Development

Both checks are **required** in a real booted agent login with the [baseline](../specs/packages.md) installed. Record nonzero UID and execution context. Use a fresh private temporary project owned by agent. Do not change global settings or use personal credentials.

## DEV-01 · Ordinary project work

- Initialize a local Git repository and inspect status without a commit. Open and save a file in the editor and create and exit a tmux session.
- Run a tiny Node assertion and a local npm test script. Exercise a project-local dependency using a small local package. Create a Python venv and run a script using its interpreter.
- Build and run a tiny C program with make and the system compiler. Check the required build tool package and actual provider versions.
- Exercise a verified HTTPS fetch with curl, a local archive round trip, and small known-input searches with rg and fd. Parse known JSON using jq and check process and disk diagnostics. Use the planned equivalents if documented.

**Pass** when expected output, successful exits and writable user-owned project artifacts demonstrate all workflows without sudo or password prompts. Record versions, commands, expected versus actual outputs and ownership. Close editor and tmux, remove only the scratch project and temporary artifacts. Fix missing tools or narrow ownership problems before repeating.

## DEV-02 · Disposable service container

Requires approved engine and privilege model, available user session and reviewed minimal validation image. Capture initial engine, socket and image state. Start the engine on demand. Inspect actual context, socket ownership, daemon user and engine security information. For rootless Docker verify the rootless security indicator. For approved Podman demonstrate the agreed Docker-compatible interface. Scope any approved rootful elevation to engine administration and commands.

Run one uniquely named disposable container from the validation image. Have it return a known value from a tiny service published on a free **loopback-only** port. Verify with a local client and inspect the actual binding during SEC-02. Record image digest, command summary, response, identity and privilege model.

**Pass** when the expected service response arrives through the intended workflow, rootless operation needs no sudo by default, and cleanup returns to the approved idle state. Stop and remove only test resources, including newly pulled test-only images and unused test volumes or networks. Stop temporary services and activating sockets. Verify the absence of the test listener without reactivating the engine. On failure investigate subordinate IDs, user manager, context and networking. Never silently switch privileges or prune unrelated resources.
