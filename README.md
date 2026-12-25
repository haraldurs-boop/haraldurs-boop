ARM64 mainline Linux bring-up, embedded/network hardening, and low-level boot and hardware diagnostics on owned hardware.

### Public Projects
- **[ferdabeinir](https://github.com/haraldurs-boop/ferdabeinir)** — Pocket travel router built on a bq Aquaris U2 (MSM8940) running mainline Linux 7.1 with static BusyBox: simultaneous `wcn36xx` uplink/AP, default-drop firewall, DNS-over-TLS, Tailscale kill-switch, and a fuel-gauge hang isolator.
- **[openclaw-snapdragon-linux](https://github.com/haraldurs-boop/openclaw-snapdragon-linux)** — Tuning notes, scheduler/DVFS mitigations, and a ~14 MB stdlib-only Python bridge for running an agent workload 24/7 on SM8250 (Samsung Galaxy S20 FE 5G) mainline Linux.
- **[tab4-kiosk-boost](https://github.com/haraldurs-boop/tab4-kiosk-boost)** — Minimal ~100-line Android WebView kiosk app and host-side watchdog for a 2014 Samsung Galaxy Tab 4 (MSM8226, LineageOS 17.1).
- **[sigdlna](https://github.com/haraldurs-boop/sigdlna)** — Freestanding ~900-line C DLNA/UPnP MediaServer (no `libc`, raw OABI syscalls, `bFLT`) for no-MMU Linux 2.4 (Sigma EM8623) media players.
- **[linux](https://github.com/haraldurs-boop/linux/tree/pmi8994-fg-release-timeout)** — Fork of `msm89x7-mainline/linux` carrying a fix for the `pmi8994_fg` SRAM release timeout (`secs_to_jiffies` -> `msecs_to_jiffies`).

### Scope & Contact
All measurements, kernel workarounds, and hardening scripts are tested strictly on owned hardware in reproducible setups.

Contact: haraldur@haraldurs.is-a.dev
