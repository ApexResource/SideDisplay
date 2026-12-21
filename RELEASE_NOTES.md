# Release Notes

## v1.12.0 (2026-12-21)

### New Features
- Purchases now go through Polar checkout. "My Orders" opens the SideDisplay customer page, where you can find your license key and deactivate a Mac.
- New "Already purchased? Find my license key" link next to Purchase on the activation screen.

### Improvements
- Existing Lemon Squeezy licenses carry over automatically — no need to re-enter your key.
- More reliable trial tracking. You can keep using the trial offline for the time you had left when you were last online.
- The trial reset label now shows the weekly reset time: next Sunday 00:00 UTC (or January 1, if that comes first).

## v1.11.1 (2026-10-01)

### Bug Fixes
- Fix the car's screen staying blank until you moved a window onto the virtual display. Most noticeable with a custom resolution.
- Fix the picture occasionally showing a black band down its right-hand side, and taking several extra seconds to appear.
- Fix the image being softer than it should be at custom resolutions wider than 1920.
- Keep the connection alive on a weak network by lowering the frame rate instead of dropping out.
- Fix touch landing in the wrong place.

### New Features
- New 0.75x scale fits more on screen at smaller text.

## v1.11.0 (2026-09-20)

### New Features
- Network setup no longer asks for your password every session. Approve SideDisplay once under System Settings › General › Login Items, and starting and stopping just works. If you skip the approval, nothing changes — you are asked for the password as before.

### Bug Fixes
- Fix screen sharing failing to start with "Virtual display not found for capture": SideDisplay now detaches its virtual display from any mirroring that macOS re-applies after the display is created (a mirrored display cannot be captured), and waits up to 5 seconds (was 2) for it to become available
- Fix "Share my internet" not working on IPv6-only cellular connections (NAT64/CLAT)

### Improvements
- Use only the Mac's own DNS servers, so setups with corporate, school, or custom DNS work more reliably
- Richer diagnostics for display and network start-up failures

## v1.10.1.4 (2026-09-19, beta)

### New Features
- Network setup no longer asks for your password every session. Approve SideDisplay once under System Settings › General › Login Items, and starting and stopping just works. If you skip the approval, nothing changes — you are asked for the password as before.

### Bug Fixes
- Harden against the "Virtual display not found for capture" error: SideDisplay now detaches its virtual display from any mirroring that macOS re-applies after the display is created (a mirrored display cannot be captured), and waits up to 5 seconds (was 2) for it to become available

### Improvements
- Richer diagnostics for display and network start-up failures

## v1.10.1.3 (2026-09-18, beta)

### Bug Fixes
- Harden against the "Virtual display not found for capture" error: SideDisplay now detaches its virtual display from any mirroring that macOS re-applies after the display is created (a mirrored display cannot be captured), and waits up to 5 seconds (was 2) for the display to become available

## v1.10.1.2 (2026-09-08, beta)

### Bug Fixes
- Fix "Share my internet" failing on IPv6-only cellular uplinks (introduced in v1.10.1.1): the carrier's link-local DNS resolver was rejected, leaving the hotspot with no upstream — it is now used with its network zone attached, so connected devices resolve and validate against real servers again

## v1.10.1.1 (2026-09-07, beta)

### Bug Fixes
- Never fall back to a hardcoded public DNS resolver: SideDisplay now uses only your Mac's own resolvers (IPv6 included, covering IPv6-only cellular uplinks), improving reliability on cellular tethering and networks that block or hijack third-party DNS

### Improvements
- Much richer connection diagnostics for "internet unreachable" reports: logs now capture DNS resolver selection (and why any resolver was skipped), the routing table, and live firewall/NAT state

## v1.10.1 (2026-07-18)

### New Features
- Add a "Bypass connectivity check" option under Hotspot → "Share my internet": SideDisplay answers Tesla/Apple connectivity-check probes locally, so a connected device stays "connected" and the SideDisplay screen loads even while real internet is shared — independently of "Allow connected devices to use the internet". The option is locked ON when internet is not shared.

### Bug Fixes
- Fix "Same network" mode serving the fake connectivity-check page instead of the SideDisplay screen when connecting to the Mac's LAN IP
- Forward DNS to the system resolver instead of a hardcoded 8.8.8.8, respecting the Mac's configured DNS

## v1.10.0.1 (2026-07-11, beta)

### New Features
- Add a "Bypass connectivity check" option under Hotspot → "Share my internet": SideDisplay answers Tesla/Apple connectivity-check probes locally, so a connected device stays "connected" and the SideDisplay screen loads even while real internet is shared. Works independently of "Allow connected devices to use the internet".

## v1.10.0 (2026-07-03)

### New Features
- Redesign Connection mode: choose "Same network" or a single "Hotspot" with a "Share my internet" / "Screen only" option
- Screen-only hotspot (loopback) now works with Tesla — use it as a second display with no internet or tethering required
- Make the loopback adapter a one-time install that persists across sessions and reboots (no admin prompt every session); add a Remove action in Connection mode that also clears it from the System Settings Internet Sharing list
- Show live connection prerequisites (internet source, Wi-Fi, Internet Sharing) and verify Internet Sharing shares from the mode's expected source before enabling Start
- Rebuild the Getting Started guide around the new connection modes (Tesla flows start by resetting the car's Wi-Fi)

### Improvements
- Various DNS and hotspot stability fixes

## v1.9.1 (2026-04-21)

### Bug Fixes
- **Internet Sharing Compatibility** — Fixed NAT issue that caused "internet unreachable" errors on Tesla and other connected devices.

## v1.9.0 (2026-03-29)

### New Features
- **Per-Display Settings** — Each display now has independent configuration for resolution mode, scale, and auto-fullscreen. Manage displays via compact card UI with popover editor.
- **Display Selection Flow** — New display selection screen lets you choose which display to view after connecting. PIN verification now happens before display selection for added security.
- **Connection Status Redesign** — New clear status flow: Idle → Starting → Ready → Connected. Connected state shows active client count out of total displays.
- **Improved Scaling** — New scale options (1x / 1.25x / 1.5x / 1.75x) with browser-side GPU scaling for sharper output at higher scales.
- **File-Based Diagnostic Logging** — New diagnostic logging system captures app settings, network interfaces, bridge, DHCP, firewall rules, virtual displays, and DNS status on start.

### Improvements
- **Single Admin Prompt** — Bridge and DNS setup now combined into one password prompt instead of two.
- **Better Error Messages** — User-friendly errors for port conflicts and invalid license keys.
- **PIN Verification UX** — Red border with shake animation on incorrect PIN entry.

### Bug Fixes
- **WebRTC Stability** — Fixed scroll causing WebRTC disconnect due to sendBeacon flooding. Handle 'disconnected' state to prevent infinite reconnect loop.
- **Client Count** — Fixed connected client count not updating on browser or WebRTC disconnect.

## v1.8.1 (2026-03-17)

### Improvements
- **Enhanced Diagnostic Report** — Now includes app version, macOS version, and server status for more accurate troubleshooting.

## v1.8.0 (2026-03-17)

### New Features
- **Faster Connection** — Extended monitor connections are now significantly faster and more reliable.
- **Diagnostic Report** — Submit diagnostic reports directly from the app with optional email for follow-up support.

## v1.7.0 (2026-03-08)

### New Features
- **Always-on Domain Access** — The `go.ss` shortcut domain is now always active. No need to toggle it on manually.
- **Internet Access Control** — Control whether connected devices can access the internet through your hotspot. Disabled by default to save hotspot data.

## v1.5.1 (2026-02-26)

### New Features
- **Multi-Display Support** — Extend up to 3 monitors simultaneously. Stream multiple screens to Tesla's web browser as well as any WebRTC-compatible browser. Use tablets like iPad for an even wider workspace.

## v1.4.1 (2026-02-24)

- macOS 15 (Sequoia) support

## v1.4.0 (2026-02-22)

### New Features
- **Touch Control** — Control your macOS directly by touching the Tesla Display. Tap, scroll, and interact with your Mac through the Tesla browser screen.

## v1.3.1 (2026-02-20)

- Minor bug fixes

## v1.1.0 (2026-02-14)

### New Features
- **PIN Protection** — Optional 4-digit PIN to prevent unauthorized access on shared networks. When enabled, browsers must enter the correct PIN before streaming starts.
- **Wi-Fi Network Support** — Now displays the access IP address when connected to a regular Wi-Fi router, not just Internet Sharing. Works on any network.
- **Configurable Port** — HTTP server port can be changed from the default (80) to avoid conflicts with other services.

## v1.0.5 (2026-02-14)

- Minor bug fixes

## v1.0.4 (2026-02-13)

- Stability improvements

## v1.0.1 (2026-02-13)

- Minor fix

## v1.0.0 (2026-02-13)

- First stable release

## v0.10.7 (2026-02-13)

- Add update check and download feature

## v0.10.6 (2026-02-13)

- Stability improvements

## v0.10.5 (2026-02-13)

Initial release.
