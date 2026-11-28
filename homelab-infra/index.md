---
title: Home lab infrastructure
type: index
date: 2026-11-29
tags: [homelab, infrastructure, index]
---

# Home lab infrastructure

Entry point for home lab notes: network, services, research and troubleshooting.

## Network and access
- **Router and Wi-Fi:** a Ubiquiti UCG does routing and DHCP. The Deco 6E mesh units are wired to it and run in AP mode.
- **Box:** `bradsmint-desktop`, LAN `192.168.1.101`, Tailscale `100.92.148.41`. Links for Brad use the Tailscale address.
- **VPN:** Tailscale. See the investigation below.

## Notes
- [[pages/home-lab-infrastructure]] is the overview: network, server hardware, Tailscale devices, running services and ports. Refreshed 2026-11-29.
- [[pages/research-traefik-infisical-authentik]] covers reverse proxy, secrets and SSO research (deferred, 2026-11-24).
- [[homelab-infra/tailscale-iphone-dropouts-2026-11-27]] is the investigation into Tailscale drop-outs: the iPhone was the cause, not the box.

## Conventions
- New home lab pages go under `homelab-infra/`. Name investigations `topic-YYYY-MM-DD`.
- The port registry lives in Max's memory (`ports.md`) and `~/Dev/AGENTS.md`. The overview page carries a summary of what is running.
- Known to be stale: the two diagrams in the overview page are from May and show the old server.
