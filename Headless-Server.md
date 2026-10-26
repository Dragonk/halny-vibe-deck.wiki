# Headless Server

Run Mistral Vibe Nexus as an always-on server: no GUI, the UI is served over HTTPS and you use it from any browser or the PWA on your phone. Typical setup: a home server or VPS that is always reachable from your LAN/VPN.

## 1. Install the app

Any Linux install works (AppImage extracted, or the install script — see [Installation](Installation)). On a server without FUSE, extract the AppImage:

```bash
mkdir -p ~/apps && cd ~/apps
# download the AppImage from the releases page, then:
chmod +x vibe-nexus-<version>-x64.AppImage
./vibe-nexus-<version>-x64.AppImage --appimage-extract
mv squashfs-root vibe-nexus-<version>
```

## 2. Set your login and password

The web server requires a login and password. The easiest way is CLI flags — Nexus generates a random salt, hashes the password with **scrypt** and saves it to the app config; the plaintext is never stored:

```bash
export APPDIR=$HOME/apps/vibe-nexus-<version>
xvfb-run -a $APPDIR/AppRun --no-sandbox --headless --serve \
  --port=8443 --user=yourname --password='your-secret'
```

Stop it with Ctrl+C once you see the `[serve] credentials saved for user: yourname` line. Credentials can also be set in **Settings → Serwer** in the GUI — both paths write the same scrypt hash to the app config.

> **Tip:** run this once to persist credentials, then start the service without the flags — your password never appears in `ps` output.

## 3. Run headless

```bash
xvfb-run -a $APPDIR/AppRun --no-sandbox --headless --serve --port=8443
```

- `--headless` — no window is created; the server runs without a desktop session
- `--serve` — starts the HTTPS server (you can also enable it in Settings so the flag is not needed)
- HTTPS uses a **self-signed certificate** by default — accept the browser warning, or pass `--cert`/`--key` with your own certificate

You should see: `[serve] HTTPS listening on https://0.0.0.0:8443`. Point your browser at `https://<server-ip>:8443` and log in.

## 4. Autostart with systemd

Create `~/.config/systemd/user/mistral-vibe-nexus.service`:

```ini
[Unit]
Description=Mistral Vibe Nexus - headless serve (HTTPS :8443)
After=network.target

[Service]
Type=simple
Environment=APPDIR=/home/YOURUSER/apps/vibe-nexus-VERSION
ExecStart=/usr/bin/xvfb-run -a /home/YOURUSER/apps/vibe-nexus-VERSION/AppRun --no-sandbox --headless --serve --port=8443
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

Enable it — and make it start at boot **without an open login session** via lingering:

```bash
systemctl --user daemon-reload
systemctl --user enable --now mistral-vibe-nexus
loginctl enable-linger $USER
```

Check status and logs:

```bash
systemctl --user status mistral-vibe-nexus
journalctl --user -u mistral-vibe-nexus -f
```

## 5. Changing the password later

```bash
systemctl --user stop mistral-vibe-nexus
xvfb-run -a $APPDIR/AppRun --no-sandbox --headless --serve --port=8443 \
  --user=yourname --password='new-secret'    # wait for credentials saved, then Ctrl+C
systemctl --user start mistral-vibe-nexus
```

Credentials are read from the config on each start, so no flags are needed in the unit file.

## 6. Updating

```bash
systemctl --user stop mistral-vibe-nexus
cd ~/apps && gh release download -R Dragonk/mistral-vibe-nexus -p 'vibe-nexus-*-x64.AppImage' --clobber
chmod +x vibe-nexus-<new>-x64.AppImage && ./vibe-nexus-<new>-x64.AppImage --appimage-extract
mv squashfs-root vibe-nexus-<new>
# update APPDIR paths in the unit file, then:
systemctl --user daemon-reload && systemctl --user start mistral-vibe-nexus
```

Desktop installs (install script) can update in place from Settings.

## Security notes

- Passwords stored as **scrypt + random salt** in the app config — never in plaintext
- Login is **rate-limited** (8 attempts / 10 min per IP)
- Session cookie is httpOnly, Secure, SameSite=Lax, with 30-day sliding expiry; the WebSocket requires the same cookie
- The server listens on all interfaces; combine it with your VPN/firewall rules. Do not expose it to the public internet with only the built-in auth.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Serve credentials not configured | Set login and password first (step 2) |
| Electron aborts with a sandbox/SUID error | Add `--no-sandbox` (or fix chrome-sandbox ownership + mode 4755) |
| Missing X server / ozone X11 error | Run under `xvfb-run -a` (or set `DISPLAY`) |
| AppImages require FUSE | Extract with `--appimage-extract` (step 1) |
| AppRun reports mistral-vibe-nexus not found | Export `APPDIR` to the extracted folder before calling `AppRun` |
| Port already in use | Change with `--port`, or stop the old instance |
