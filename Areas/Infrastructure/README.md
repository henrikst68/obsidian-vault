---
created: '2027-01-01'
status: active
tags:
  - infrastructure
type: index
updated: '2027-01-01'
---
# Infrastructure - current state

This note is the entry point for the home infrastructure. Where an older note disagrees, this one applies.

"Verified" means checked directly on 2027-01-01 from the Pi. "From notes" means copied from an earlier note and not checked again.

## Topology

| Node | Role | Address | Status |
|---|---|---|---|
| Hetzner VPS (`ubuntu-4gb-nbg1-1`) | Public ingress, Caddy, vault MCP (:3100), shell MCP (:3101) | Public 178.104.150.20, WG 10.241.173.6 | Verified: WG handshake recent, ports 22/443/3100/3101 open over WG |
| Raspberry Pi | WireGuard hub, Home Assistant, Pi-hole, web apps | LAN 192.168.1.2, WG 10.241.173.1 | Verified |
| Home WAN | WireGuard endpoint (:51820) | 90.185.97.137 | Verified. No working DDNS |

The networks are connected: Hetzner reaches the Pi and the LAN through the WireGuard tunnel.

There are **two public ingress paths**:
1. Hetzner + Caddy: `mcp.magleblik.dk`, `pi.magleblik.dk`
2. Tailscale Funnel: `https://pi.tail63e8cd.ts.net` -> Pi `127.0.0.1:8080` (Caddy). Verified on. See [[Pi-Webapp-Hosting-Tailscale]].

## WireGuard peers

The Pi restarted about 9 days before this check, so "none" means no handshake since then.

| Address | Device | Handshake since restart |
|---|---|---|
| .2 | HenrikMobil | none |
| .4 | DortheMobil | yes |
| .5 | DortheIpad | none |
| .6 | Hetzner | yes |
| .7 | SamsungS24 | none |
| .8 | Yoga | none |
| .9 | Asus | none |

## Claude access

| Connector | Reaches | Available from |
|---|---|---|
| Hetzner MCP (`mcp.magleblik.dk`) | This vault, notes only | claude.ai and Claude Desktop |
| `pi.magleblik.dk` | Pi shell as `piadmin` (has sudo) | claude.ai and Claude Desktop |
| `hetzner-shell` (10.241.173.6:3101) | Hetzner shell, unprivileged user, no sudo | Claude Desktop on a WireGuard device only |

Details and troubleshooting: [[MCP-Connector-Checklist]].

## Containers on the Pi (verified)

Home Assistant 2026.12.2, Pi-hole v6, matter-server 7.0.0b0, Mosquitto, Caddy, Craniolog, filament-manager, Postgres 16, Supabase (kong, auth, rest, meta, db).

- AITrainingCoach is no longer on the Pi: no container (running or stopped) and no folder in `/opt/apps` (verified). No note records when or why it was removed.
- No note records the Home Assistant upgrade from 2026.11.2 to 2026.12.2.

## Standing security rules

- Port 3101 is never exposed on the public interface. WireGuard or LAN only.
- No public IP allowlisting for 3101.
- Changes that cannot be undone need Henrik's approval. Detection and alerting may run without it.
- Pi MCP (:8765) accepts only loopback and 10.241.173.6, through nftables table `mcp_guard` (verified active).

## Open items

**Security**
- [ ] Pi SSH accepts passwords (verified: `PasswordAuthentication yes`)
- [ ] Pi has no general host firewall, only the rule for :8765. `ufw` is not installed (verified)
- [ ] Supabase public signup: proposed `GOTRUE_DISABLE_SIGNUP=true` (from notes 2026-11-04, not checked)
- [ ] `obsidian-mcp.service` runs as root on Hetzner without sandboxing (from notes, not checked)
- [ ] Rotate the Pi-hole web password (from notes 2026-10-23, not checked)
- [ ] Tado debug logging writes the refresh token to the HA log (from notes 2026-11-17, not checked)

**Reliability**
- [ ] Pi host DNS still points to Tailscale MagicDNS (verified: `100.100.100.100`). Same dependency as in [[Incident-2026-09-14-HA-DNS-Tailscale]]. Proposed fix: `tailscale set --accept-dns=false`
- [ ] Vault MCP drops under load. Observed three times on 2027-01-01: after many calls in a short time it answered `Bad Gateway`, then recovered without manual action. No data was lost. Hypothesis, not checked: `supergateway` starts one process per request and the server runs out of memory. Check `journalctl -u obsidian-mcp` and `journalctl -k` for out-of-memory messages (needs Hetzner shell). Until then: small batches, and list the folder after an error before repeating a write
- [ ] No DDNS: a new WAN address breaks all WireGuard peers
- [ ] WireGuard does not start automatically on Yoga (from notes)
- [ ] Tado: the cloud integration does not support this home. Decided in Dec 2026 to re-pair the devices through Matter. Progress not checked. See [[Incident-2026-10-09-Tado-Matter]]

**Access**
- [ ] `piadmin` key is not authorized on Hetzner, so there is no Pi -> Hetzner SSH fallback (from notes)

## Notes in this area

**Reference**
- [[MCP-Connector-Checklist]] - connectors, limits per Claude surface, past faults
- [[Pi-Webapp-Hosting-Tailscale]] - Funnel and web app stack
- [[Resources/Hetzner-Infrastructure|Hetzner-Infrastructure]] - services, paths and git sync on the VPS
- [[Netatmo-Webhook-429-Fix]] - polling mode instead of webhooks

**Project history**
- [[Home-Network-Agent-Project]] - decisions and hardening, May to July 2026
- [[TODO-document-wireguard-vpn]] - WireGuard setup history

**Events**
- [[2026-11-17-HA-Upgrade-2026.11.2]]
- [[Security-Check-2026-11-04]]
- [[2026-10-23-Pihole-v6-upgrade-PHP2Shell]]
- [[Incident-2026-10-09-Tado-Matter]]
- [[Health-Check-2026-10-04]]
- [[Incident-2026-09-14-HA-DNS-Tailscale]]

**Related area**
- [[Areas/HomeAutomation/README|Home Automation]]

## Log

- 2027-01-01: Created from the existing notes plus a read-only check on the Pi. Reason: the current state was spread over several notes, and the top of [[Home-Network-Agent-Project]] was out of date.
