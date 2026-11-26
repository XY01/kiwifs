---
title: "Tailscale drop-outs: iPhone vs the Linux box (2026-11-26/27)"
type: investigation
status: concluded
date: 2026-11-27
tags: [homelab, tailscale, network, iphone, troubleshooting]
---

# Tailscale drop-outs: iPhone vs the Linux box

Part of [[homelab-infra/index]]. Brad had Tailscale connectivity drop-outs and could not tell whether his iPhone or the Linux box (`bradsmint-desktop`, Tailscale IP `100.92.148.41`, LAN `192.168.1.101`) was the cause.

**Verdict: the iPhone.** The box and the home network were clean for the whole test.

## Method
Two background loggers ran on the box for about 10 hours, 2026-11-26 20:51 to 2026-11-27 07:30 (local time, AEDT). They live in `~/.orca/bots/max/monitor/`:
- `ts-monitor.sh` -> `ts-monitor.log`, every ~25 s: router ping (`192.168.1.1`), internet ping (`1.1.1.1`), Tailscale backend state and health warnings, and `tailscale ping` to the phone.
- `ts-phone-monitor.sh` -> `ts-phone.log`, every ~7 s: `tailscale ping bradphone`, a plain LAN ping to the phone (`192.168.1.218`), and the peer's state from `tailscale status --json` (online, direct address or DERP relay, handshake, rx/tx).

## Results

**This box**
- 1,639 checks, **0 failures** on the router or internet, no gaps in the log.
- Tailscale stayed `Running` with no health warnings.
- Nearest DERP relay was Sydney at about 13 ms.

**iPhone** (5,209 checks)

| What                      | Result      |
| ------------------------- | ----------- |
| Direct over the LAN       | 467 (9%)    |
| Via the Sydney DERP relay | 4,534 (87%) |
| Tailscale ping timeouts   | 208 (4%)    |
| Plain LAN ping unanswered | 1,060 (20%) |

- **Overnight, 00:04-06:27:** relay only, 0 timeouts. The phone was asleep or on cellular, but still reachable. It was not truly offline.
- **Bad stretches:** 22:49-23:20 (several gaps of 90-200 s) and 06:30-07:30. The longest outage was 06:38-06:43, about 5 minutes. Tailscale showed the peer **offline** for 30 checks, 06:39-06:45.
- These match network changes (home Wi-Fi <-> cellular) or the Tailscale app waking from suspension. After each one the connection went direct again.

## Likely cause and fixes to try (on the iPhone)
- Keep the Tailscale VPN toggle on.
- Turn off Low Power Mode and Low Data Mode for the home Wi-Fi.
- Turn off "Private Wi-Fi Address" for the home network.
- Allow Background App Refresh for Tailscale.

## Other notes
- `tailscale status` also lists offline peers: `brad-vivo`, `hptop` (offline 21 h at the time), `buildbox` (207 d), `lenovo-idea-tab-pro...` (148 d). The "derp-5 does not know about peer" log lines are probably from those.
- `bradlegion` (Windows laptop) connected directly over the LAN.
- If the drop-outs continue after the phone settings change, re-run the loggers for another night and compare.
