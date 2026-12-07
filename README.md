# LinShell PKG Wrapper

A smart `pkg` command wrapper for LinShell (Debian) that supports standard `apt`/`dpkg` actions alongside custom installers like `cloudflared`.

## Features
- `pkg update` & `pkg upgrade`
- `pkg install <name>` (with special support for `cloudflared` binary install)
- `pkg uninstall <name>` & `pkg reinstall <name>`
- `pkg search <query>` & `pkg list-installed`

## Quick Setup
```bash
sudo cp pkg /usr/local/bin/pkg
sudo chmod +x /usr/local/bin/pkg
pkg install cloudflared
