# On-demand remote desktop

## Required session

Retain a usable SPICE text console. Start a real Xorg session through XRDP with the xorgxrdp backend only on authenticated request. Use `agent` and its private login password. Follow [network policy](networking.md) for transport. Confirm root login is disabled in the effective session manager policy.

- Resolve current sources for xrdp and xorgxrdp, compatible Xorg ABI, PAM/session support, TLS certificate access, unit names and startup files. Apply [package review](packages.md) to any AUR source. If unavailable or incompatible, stop this branch and ask before choosing an alternative. A substitute cannot earn a required XRDP pass without a requirements change.
- Trace the installed session manager's startup script through the actual user session hook. Check whether it reads `~/.xinitrc` before relying on it. Preserve needed initialization and start i3 in the foreground, typically with `exec i3`. Supply a working D-Bus session, reusing an existing bus where appropriate. Avoid duplicate sessions and first-run prompts.
- Prefer i3-wm, i3status through i3bar, dmenu, Alacritty and DejaVu fonts. Select a lightweight terminal such as xterm if virtual rendering is unreliable. Keep an agent-owned i3 config and record the actual bindings in the handoff.

| Action | Suggested binding |
| --- | --- |
| Terminal and launcher | Mod+Enter and Mod+d |
| Workspaces | Mod+1 through Mod+9 |
| Horizontal and vertical splits | Mod+h and Mod+v followed by opening another window |
| End session deliberately | Mod+Shift+e with confirmation |

Choose a modifier that reaches the guest through Remmina. Keep independent work in a detached tmux session started outside XRDP. A disconnect can leave the graphical session alive. Explicitly exit it before idle measurement. Headless tests must run without a display.

## Optional and excluded

Add only required session helpers. No default graphical display manager, autologin, persistent idle desktop, compositor, KDE, GNOME or XFCE. Verify DESK-01, DESK-02, SEC-01, SEC-02 and RES-02 using [Arch XRDP](https://wiki.archlinux.org/title/Xrdp), [xorgxrdp](https://github.com/neutrinolabs/xorgxrdp), [Arch i3](https://wiki.archlinux.org/title/I3) and the [i3 guide](https://i3wm.org/docs/userguide.html).
