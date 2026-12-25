# Remote desktop

Both checks are **required** on the booted guest with the operator using Remmina. Prerequisites are a verified guest, reviewed access policy, working key login, chosen transport and private guest password. Follow [connection instructions](../specs/networking.md). Record operator observations without screenshots containing private data.

## DESK-01 · Actual i3 session

Have the operator authenticate as agent using the Xorg backend. Check session ownership, Xorg and xorgxrdp backend evidence, `i3-msg -t get_version` and session bus availability. Use the actual [bindings](../specs/desktop.md) to open a terminal, run a utility through the launcher, switch workspaces and demonstrate both splits. Check readable text, status bar and responsiveness during ordinary terminal use.

**Pass** when the authenticated Xorg session runs i3 as agent and every action works. Record backend, user, i3 version, terminal, bindings, status and operator usability assessment. Run WEB-01 while connected. Close test windows but retain the session for DESK-02. If startup fails, inspect session hook, permissions, PAM, D-Bus and Xorg package compatibility through SPICE. Stop remote changes until diagnosed.

## DESK-02 · Disconnect and independent work

Requires DESK-01. From a separate SSH or console login as agent start a uniquely named detached tmux session running a bounded task that writes a timestamp or incrementing counter every few seconds to a private temporary file. Keep the independent login open. Record session identity, task identity and initial value. Disconnect Remmina without logging out. Wait several intervals, observe progress independently, then reconnect and authenticate as needed.

**Pass** when Remmina reconnects to a working desktop and the same independent task progresses across disconnect and reconnect without restart. Record times and values before, during and after, plus whether the graphical session was reused. If work stops, review process ownership, session lifetime and disconnect policy. A disconnected headed browser need not survive.

Stop only the test task and its tmux session, remove the temporary file, exit i3 deliberately and confirm logout. Close Remmina and the test tunnel. Verify no abandoned graphical session before RES-02.
