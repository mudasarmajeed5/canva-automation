# Canva Automation Display Problem — FIXED

## Root cause

When a download was triggered, automation reported that the Canva **Share**
button was not found. The chain was:

1. The systemd service set `DISPLAY=:2`, but no X server ran on `:2`
   (the machine only had Xorg on `:0`, owned by lightdm with a root-only
   auth file the service user cannot read).
2. `canva_bot._headless_mode()` detected the missing `/tmp/.X11-unix/X2`
   socket and fell back to **headless** Chrome.
3. In headless mode Canva sits behind a Cloudflare challenge
   ("We'll have you designing again soon" / "Verifying…") that never
   clears, so the editor never loads and the Share button never appears
   (`CANVA_BUTTON_NOT_FOUND — Share button not found — is this an edit link?`).
   The profile was logged in all along; the page simply never got past
   Cloudflare.

## Fix

Run a user-owned Xvfb-class display on `:2` with Xauthority configured —
no root/Xorg access to `:0` required:

- New unit `server/deploy/canva-display.service` (installed to
  `~/.config/systemd/user/`, linger enabled so it survives logout/reboot):
  - starts `Xvnc :2` as the service user,
  - `ExecStartPre` ensures a `MIT-MAGIC-COOKIE-1` entry for `:2` exists in
    `~/.Xauthority` (the service user's default Xauthority), so Chrome can
    connect,
  - VNC listener is localhost-only (`-SecurityTypes None -localhost 1`,
    port 5902); the X socket is `/tmp/.X11-unix/X2`.
- `server/deploy/canva-automation.service` keeps `DISPLAY=:2` — it now
  resolves to a real display, so `_headless_mode()` returns headed mode.

## Verification (2026-12-01, diagnosis only — no jobs run, nothing uploaded)

1. `DISPLAY=:2 xdpyinfo` succeeds with the service user's cookie.
2. `check_session.py` (headed Chrome): **logged in** (27 canva.com cookies,
   Cloudflare passed).
3. `test_download.py` against three of the failing links — all succeeded:
   - `canva.link/qeymgls5jxt0d1f` → `First-Class-Story-1-Dec-2026.png` (2.9 MB)
   - `canva.link/bz3fi0565ysqq3c` → `Excel-Story-3-Dec-2026/` (zip carousel,
     2 PNGs, extracted)
   - `canva.link/7zetbe6300ucacq` → `First-Class-Story-3-Dec-2026.png` (2.5 MB)
4. The running `canva-automation.service` itself reports `logged in` on
   `/` (its session check launches Chrome on `:2` from the service process).
5. No Drive/Sheets steps were exercised; the download tests used
   `server/test_download.py` with a temp destination only.

## Current status

Fixed and verified. The display service is enabled
(`systemctl --user enable --now canva-display`); Chrome opens headed on
`:2`, the Canva session is logged in, and downloads complete. Frontend
jobs were intentionally not triggered today.
