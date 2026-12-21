# VPN Spaces — Omarchy Bar Widget

![VPN Spaces Bar Widget preview](preview.png)

Top-bar status and quick-control widget for [omarchy-vpn-spaces](https://github.com/Acid-hastam/omarchy-vpn-spaces) isolated WireGuard network namespaces.

Shows how many VPN namespaces are currently active, each tunnel's last WireGuard handshake age, and one-click actions (**Start**, **Restart**, **Stop**, **IP Info**) without leaving your desktop.

## Features

- Live active namespace counter in the Omarchy top bar (right-click to refresh)
- Popup card listing every configured profile from `~/.config/omarchy/vpn-spaces/profiles.json`
- Handshake age via `vpn-netns status --json` (gracefully falls back if an older `vpn-netns` is installed)
- One-click **Start**, **Restart**, **Stop**, and **IP Info** actions with validated profile slugs
- Follows Omarchy theme, fonts, RTL mirroring, and `Commons.Translations` (`i18n/en.json`)
- Safe `Text.PlainText` rendering on all dynamic text sinks

## Requirements

- Omarchy with `omarchy-shell`
- [omarchy-vpn-spaces](https://github.com/Acid-hastam/omarchy-vpn-spaces) (`v2.0+` recommended for JSON handshake status)
- Passwordless `sudoers` rule for `/usr/local/bin/vpn-netns` (configured automatically by `omarchy-vpn-spaces`)

## Install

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

## Security Notes

- Validates every profile slug against `^[a-z0-9][a-z0-9_-]{0,11}$` before running any command.
- Caps profile list size (`16`) and label lengths, and sets `textFormat: Text.PlainText` on every `Text` item.
- Makes no network requests of its own; **IP Info** only opens your terminal inside the selected VPN namespace when clicked.

## License

MIT
