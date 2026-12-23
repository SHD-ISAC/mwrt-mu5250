# SHD-ISAC Custom Patches for Mwrt-Mu5250 (`shd-custom-25.12.7` branch)

Atomic, upstream-rebaseable patch series ported from `SHD-ISAC/mu5250` and rebased onto upstream `main` (`3eba160614e313fae64bc578ba801216f25b8120`, OpenWrt `25.12.7`):

1. `0001-wifi-5g6g-80211kvr-unified-ssid.patch`
   - Default to `5g_6g` (`prefer_pair '5g_6g'`, 2.4 GHz disabled, 6 GHz enabled) in `rootfs-overlay/etc/config/u60_wifi`.
   - Unify initial tri-band SSID/key from stock 5 GHz (fallback 2.4 GHz -> `Mwrt_U60Pro`) in `boot-dual-slot/u60-install.sh.in`.
   - Enable 802.11k/v across all bands and 802.11r (`FT-PSK`/`FT-SAE`) in **non-MLO mode only** in `rootfs-overlay/usr/sbin/u60-wifi-mgr`, with LuCI toggles in `wifi.js`.
2. `0002-power-configurable-charge-limit-20-95.patch`
   - Add configurable charge limit (`20%–95%` with `lim - 2` hysteresis) across `u60-ctl`, `u60-modemd`, `u60-api`, `modem.js`, `app.js`, and `native-screen` (`state.h`, `state.c`, `ui_main.c`).
   - Preserve stock `5.15` `customer_mode=2` behavior only when `has_zte_fg && lim == 80`; on mainline Linux `7.3.9` (`!has_zte_fg`, where `customer_mode` is a memory stub) or any `lim != 80`, enforce real hardware current cutoff via `restrict_chg=1` + `restrict_cur=0`.
   - Rebased cleanly onto `3eba1606`: preserves upstream `g_usb_peer_no_sink_chg` / `ext_usb_in` Type-C reverse-charge sink guard in `u60-modemd`, and widens `tbuf[48]` -> `tbuf[64]` in `ui_main.c` (`ACT_CHG_POLICY_SET`) to avoid truncating Chinese toast text.

`SHD-ISAC/mwrt-mu5250-build` applies `patches/shd-custom/*.patch` idempotently during CI builds (skipping if already applied to the working tree).

To materialize these patches directly into tracked files locally:
```bash
git apply patches/shd-custom/0001-wifi-5g6g-80211kvr-unified-ssid.patch
git apply patches/shd-custom/0002-power-configurable-charge-limit-20-95.patch
```
