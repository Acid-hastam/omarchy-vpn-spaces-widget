# VPN Spaces — Omarchy Bar Widget

![VPN Spaces Bar Widget preview](preview.png)

Top-bar status and quick-control widget for [omarchy-vpn-spaces](https://github.com/Acid-hastam/omarchy-vpn-spaces) isolated WireGuard network namespaces.

Shows verified active tunnels, each tunnel's last WireGuard handshake age, and one-click actions (**Start**, **Restart**, **Stop**, **IP Info**) without leaving your desktop.

## Features

- Live counter of **verified** active WireGuard tunnels in the Omarchy top bar (right-click to refresh)
- Vertical and horizontal bar layout support (`root.vertical` / `root.barSize`)
- Popup card listing every configured profile from `~/.config/omarchy/vpn-spaces/profiles.json`
- Fail-closed status probing (`UP`, `DOWN`, `NO TUNNEL`, `UNKNOWN`) — never treats namespace existence alone as a working tunnel
- Bounded status queries: `3s` per-profile `timeout`, `6s` overall probe deadline, `4 KiB` per-profile output cap, and `64 KiB` total output cap
- One-click **Start**, **Restart**, **Stop**, and **IP Info** actions with validated profile slugs
- Follows Omarchy theme, fonts, RTL mirroring, and `Commons.Translations` (`i18n/en.json`)
- Safe `Text.PlainText` rendering on all dynamic text sinks

## Requirements & Pinned Privileged Companion

- Omarchy with `omarchy-shell`, `util-linux` (`flock`, `nsenter`, `setpriv`), `iproute2`, `wireguard-tools`, `python3`, `sudo`
- Companion helper pinned to release [`v2.0.1`](https://github.com/Acid-hastam/omarchy-vpn-spaces/releases/tag/v2.0.1) — **required** commit verification (`0bf9cedaff75949d5ab640f3cb5a25ba8acec18c`), because GitHub releases/tags are mutable:

```bash
git clone --no-checkout https://github.com/Acid-hastam/omarchy-vpn-spaces.git
cd omarchy-vpn-spaces
git checkout 0bf9cedaff75949d5ab640f3cb5a25ba8acec18c
test "$(git rev-parse HEAD)" = "0bf9cedaff75949d5ab640f3cb5a25ba8acec18c"
```

### Verify & Install Companion Helper

You can either run `./install.sh` after inspecting `bin/vpn-netns`, or install the privileged helper manually so you control every root-owned file:

```bash
# 1. Install helper binaries (root-owned, non-writable by users)
sudo install -d -o root -g root -m 0700 /etc/vpn-netns
sudo install -o root -g root -m 0755 bin/vpn-netns /usr/local/bin/vpn-netns
sudo install -o root -g root -m 0755 bin/vpn-launch /usr/local/bin/vpn-launch
sudo install -o root -g root -m 0755 bin/vpn-open-url /usr/local/bin/vpn-open-url

# 2. Add each WireGuard profile config as 0600 root:root (see examples/profile.conf.example)
#    e.g. /etc/vpn-netns/turkey.conf
#    and set /etc/vpn-netns/default-profile (0644 root:root) if desired.

# 3. Install the exact sudoers rule (replace <user> and <slug> with your username and profile slugs)
sudo tee /etc/sudoers.d/vpn-netns >/dev/null <<'EOF'
<user> ALL=(root) NOPASSWD: /usr/local/bin/vpn-netns version, /usr/local/bin/vpn-netns list-profiles, /usr/local/bin/vpn-netns ensure, /usr/local/bin/vpn-netns up, /usr/local/bin/vpn-netns down, /usr/local/bin/vpn-netns restart, /usr/local/bin/vpn-netns health, /usr/local/bin/vpn-netns status, /usr/local/bin/vpn-netns status *, /usr/local/bin/vpn-netns exec-user *, /usr/local/bin/vpn-netns --profile <slug> *
EOF
sudo chmod 0440 /etc/sudoers.d/vpn-netns
sudo visudo -cf /etc/sudoers.d/vpn-netns
```

Notice there is **no `SETENV:`** flag in the sudoers rule. `vpn-netns` v2.0.1 resets `PATH`/`IFS`, strips dangerous loader/shell environment variables, derives namespace/interface names solely from validated slugs, validates `VPN_STALE_HANDSHAKE_SECS`, serializes mutations with `flock`, and drops privileges back to the invoking user via `setpriv` before executing any command passed to `exec-user`.

### Status States

- **UP**: `vpn-netns status --json` succeeded and verified `"up": true` (interface and required routes present). Counted as active.
- **DOWN**: The namespace file does not exist (`/var/run/netns/vpn-<slug>` or legacy `vpn-tr`/`vpn-de`).
- **NO TUNNEL**: The namespace exists, but `vpn-netns status --json` reported `"netns_exists": true, "up": false`. Not counted as active.
- **UNKNOWN**: The namespace exists, but the status query failed (non-matching exit code), timed out, returned invalid/truncated/oversized JSON, or the outer probe process exited abnormally. Not counted as active (shown with `?` in the bar if no verified tunnels are up).

## Install Widget

```bash
git clone https://github.com/Acid-hastam/omarchy-vpn-spaces-widget.git \
  ~/.config/omarchy/plugins/io.github.acid-hastam.vpn-spaces
omarchy plugin validate ~/.config/omarchy/plugins/io.github.acid-hastam.vpn-spaces
omarchy bar put io.github.acid-hastam.vpn-spaces --section right
```

## Remove

```bash
omarchy plugin disable io.github.acid-hastam.vpn-spaces
rm -rf ~/.config/omarchy/plugins/io.github.acid-hastam.vpn-spaces
```

To also remove the privileged helper and sudoers file, run `./bin/omarchy-vpn-spaces uninstall` in the companion repo (or remove `/usr/local/bin/vpn-*`, `/etc/sudoers.d/vpn-netns`, and `/etc/vpn-netns`).

## Security Notes

- Validates every profile slug against `^[a-z0-9][a-z0-9_-]{0,11}$` before running any command.
- Caps profile list size (`16`), label lengths, per-profile output (`4 KiB`, enforced while streaming before buffering), total output (`64 KiB`), and probe duration (`3s` per profile / `6s` overall deadline).
- Accepts status JSON only when the probe exits cleanly (`0` for `up: true`, `1` for `up: false`), completes within the deadline, and stays within the byte limit; otherwise fails closed to `UNKNOWN`.
- Sets `textFormat: Text.PlainText` on every `Text` item.
- Makes no network requests of its own; **IP Info** only opens your terminal inside the selected VPN namespace when clicked.

## License

MIT
