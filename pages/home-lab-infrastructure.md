---
title: Home Lab Infrastructure
tags: [home-lab, infrastructure, network, services]
created: 2026-05-10T14:18:00+10:00
updated: 2026-11-29T10:05:00+11:00
---

# Home Lab Infrastructure

Refreshed 2026-11-29 from the live machine. Start at [[homelab-infra/index]]. The older May 2026 version listed a different LAN IP, a different server and services that no longer exist.

## Network

| Item                    | Value                                            |
| ----------------------- | ------------------------------------------------ |
| Router / DHCP           | Ubiquiti UCG                                     |
| Wi-Fi                   | Deco 6E mesh units, wired to the UCG, in AP mode |
| Subnet                  | 192.168.1.0/24 (gateway 192.168.1.1)             |
| This box, LAN           | 192.168.1.101                                    |
| This box, Tailscale     | 100.92.148.41 (`bradsmint-desktop`)              |
| Nearest Tailscale relay | Sydney (about 13 ms)                             |

Links for Brad use the Tailscale address, not the 192.168 one.

## Server

- **Host:** `BradsMint-Desktop`, a ZOTAC ZBOX (EN72080V family)
- **CPU:** Intel Core i5-9300H
- **RAM:** 16 GB
- **GPU:** NVIDIA GeForce RTX 2060
- **Disk:** 228 GB root, 81% used (175 GB)
- **OS:** Linux Mint 22.3, kernel 7.0

## Tailscale devices (2026-11-29)

| Device                                | OS      | State                                                                             |
| ------------------------------------- | ------- | --------------------------------------------------------------------------------- |
| bradsmint-desktop (this box)          | Linux   | online                                                                            |
| bradphone                             | iOS     | online, but drops out; see [[homelab-infra/tailscale-iphone-dropouts-2026-11-27]] |
| brad-vivo                             | Windows | seen active                                                                       |
| bradlegion                            | Windows | offline                                                                           |
| rc-au-lp10                            | Windows | no recent state                                                                   |
| hptop, buildbox                       | Linux   | offline (buildbox for months)                                                     |
| galaxy-s20-fe-5g, lenovo-idea-tab-pro | Android | offline                                                                           |

## Services running

Anything marked "all" listens on every interface (LAN and Tailscale). "tailnet" means the Tailscale address only.

| Port   | Bind                  | Service                                                       | Source                    |
| ------ | --------------------- | ------------------------------------------------------------- | ------------------------- |
| 22     | all                   | SSH                                                           | system                    |
| 443    | tailnet               | Tailscale Serve (HTTPS front for tailnet services)            | Tailscale                 |
| 3010   | all                   | WebGPU demo server (user unit `webgpu-server`)                | Personal/WebGPU           |
| 3333   | local                 | KiwiFS (this knowledge base)                                  | ThirdParty/kiwifs         |
| 3443   | all                   | Caddy HTTPS                                                   | caddy                     |
| 3835   | all                   | socat forward to open-design (to 127.0.0.1:33935)             | ThirdParty/open-design    |
| 5001   | all                   | Dockge (docker)                                               | docker                    |
| 6768   | all                   | Orca                                                          | Orca                      |
| 7080   | all                   | servo dashboard                                               | Personal/servo            |
| 8081   | local                 | Vaultwarden (docker, behind the vaultwarden-caddy container)  | ThirdParty/vaultwarden    |
| 8443   | all                   | Memba (web, HTTPS)                                            | Personal/Memba            |
| 8447   | all                   | taskbelt (`tb`): tasks API, web app, hands tasks to Orca bots | Personal/taskbelt         |
| 8791   | local + tailnet HTTPS | GitHub Awesome digest (`github-awesome.service`)              | ~/Documents/GitHubAwesome |
| 11434  | local                 | Ollama                                                        | system                    |
| 21118  | all                   | RustDesk                                                      | system                    |

**Temporary previews** (Puddle design work; they come and go): 8460 (scoreboard front end), 8470 (design mock-up), 8481 (scan front end, local), 8490 and 8493 (p00 site). Ports 8446, 8480, 8491 and 8492 are on the Tailscale address only.

**Not identified yet:** 8446, 8480, 8491, 8492 (tailnet), 18443 and 45549. Their owning process is not visible without root.

The full port registry, including ports configured in repos but not running and the free ranges (8450-8499 and 9000-9099), is in `~/Dev/AGENTS.md` and Max's `memory/ports.md`.

## Data and repos

Code lives under `~/Dev/` in three groups: `Personal/`, `Puddle/` and `ThirdParty/`. `~/Dev/AGENTS.md` has the repo index.

- **Personal:** ai-workflow, fence-bracket, Memba, servo, SplashPainter27, taskbelt, Unity-6-3-Packages, WebGPU
- **Puddle:** Puddle-Backend, Puddle-Main, Puddle-Tracking, Puddle-Unity, Puddle-Tablet-Queuing-Frontend (plus a design preview checkout)
- **ThirdParty:** kiwifs, modern-web-guidance, neutts-air, open-design, Rumble-2-Flash, rumble-test, safeagents, ui-sdk, vaultwarden

## Access

- Tailscale is the way in from outside the house. Services on "all" are also reachable on the LAN.
- Vaultwarden is the password manager (local-only port, fronted by Caddy).
- RustDesk (21118) gives remote desktop.

## KiwiFS

KiwiFS runs on `localhost:3333`. It holds this knowledge base: `pages/` for permanent notes, `episodes/` for temporary notes, `assets/` for images and `homelab-infra/` for home lab investigations. The May note listed several separate spaces (default, family, projects, research, agent); I have not re-checked those, so treat that list as unverified.

## Diagrams

The two diagrams below are from May and not yet redrawn. They show the old server and services.

![Infra Diagram](assets/infra-diagram.png)
![KiwiFS Spaces](assets/kiwifs-diagram.png)

## Related
- [[homelab-infra/index]]
- [[pages/research-traefik-infisical-authentik]]
- [[homelab-infra/tailscale-iphone-dropouts-2026-11-27]]
