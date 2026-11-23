---
title: "Research: Traefik, Infisical, Authentik for the home lab"
type: research
status: deferred
date: 2026-11-24
tags: [homelab, self-hosting, research, sso, secrets, reverse-proxy]
---

# Research: Traefik, Infisical, Authentik

Assessment of three self-hosted services for the home lab. Context: the lab already uses **Tailscale**, and services are tracked in a port registry rather than behind a proxy. See also [[home-lab-infrastructure]].

**Decision (2026-11-24): none adopted now.** Notes below are for later use.

## Summary

| Service   | Purpose                                                                       | Fit today                                                    | Verdict                                                         |
| --------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------- |
| Traefik   | Reverse proxy, routing, TLS                                                   | Low: Tailscale already gives encrypted, authenticated access | Skip. Use Tailscale Serve/MagicDNS if HTTPS or names are wanted |
| Infisical | Machine secrets manager (per-project/env, CLI/SDK injection, rotation, audit) | Medium-low: heavy for a few repos                            | Vaultwarden first; Infisical only if `.env` sprawl hurts        |
| Authentik | SSO/IdP (OIDC, SAML, LDAP, forward-auth, MFA)                                 | Medium: good idea, high cost                                 | Defer; try Pocket ID or Authelia first                          |

## Traefik
- Tailscale already encrypts and authenticates access to every service by `100.x` IP and port.
- Traefik adds per-app hostnames, automatic TLS, one entry port and Docker-label routing.
- Cheaper alternatives: **Tailscale Serve** (HTTPS per service on the `*.ts.net` name) and **MagicDNS**.
- Becomes worthwhile when: clean per-app hostnames are wanted, many Dockerised services need auto-routing, or a **forward-auth** hook is needed for an SSO provider.

## Infisical vs Vaultwarden
- **Vaultwarden**: Bitwarden-compatible password manager for humans (logins, notes, autofill). Very light: one small container.
- **Infisical**: secrets manager for machines. Per-project and per-environment secrets, runtime injection through CLI/SDK, rotation, dynamic secrets, audit logs. Needs Postgres and Redis, with more upkeep.
- Vaultwarden can hold API keys and app secrets as notes or custom fields. The Bitwarden CLI can fetch them, but retrieval is clunkier. Bitwarden Secrets Manager is not fully supported by Vaultwarden.
- Personal or small team with a handful of repos: `.env` files plus Vaultwarden is enough.
- Infisical pays off with many apps and environments, a team, or a need for rotation and audit trails.

## Authentik
- Gives one login across apps: OIDC, SAML, LDAP, forward-auth for apps with no auth of their own, MFA, per-user and per-group access.
- Cost: Postgres, Redis, a server and a worker, about 1-2 GB RAM. Every app must be wired to it, and it is a single point of failure for all of them.
- Tailscale already supplies network-level identity: ACLs, per-user access, and Tailscale Serve identity headers cover "only these people reach this app".
- Lighter alternatives:
  - **Pocket ID**: passkey-only OIDC, tiny.
  - **Authelia**: lightweight forward-auth.
  - Keycloak is heavier than Authentik.
- Worth it when several people use several apps that support OIDC. Overkill when one person uses mostly their own apps.

## Suggested adoption order
1. Stay on Tailscale; add Tailscale Serve for HTTPS.
2. Add Vaultwarden.
3. Add SSO (Pocket ID, Authelia or Authentik) once the app count justifies it. This also brings Traefik back as the forward-auth proxy.
4. Add Infisical only if secrets sprawl across `~/Dev` becomes painful.

## Revisit triggers
- More than one regular user of the lab.
- Three or more apps with their own logins or tokens.
- Wanting named URLs or HTTPS without port numbers.
- `.env` files duplicated across many repos, or a need for rotation and audit.

## Before adding any of these
Refresh the port registry (`memory/ports.md` in Max's home) and update `~/Dev/AGENTS.md`.
