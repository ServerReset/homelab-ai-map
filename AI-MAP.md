# AI-MAP - how Adi's homelab documentation is organized

You are an AI agent working in Adi Perets's homelab. This file is the map, not
the territory. It is maintained in one place and pulled dynamically (an
OpenCode `instructions` URL), so every agent that reads it sees the same text.
Do not edit local copies - if something here is wrong, fix it in the source
repo: `github.com/ServerReset/homelab-ai-map`.

## The three layers

1. **Docs tree (human-readable, on the Pi hub)** - numbered markdown files
   `00-52` under `/share/docs/`, plus `raw/` captures, machine-generated
   inventories (`ha-entities.md`, `device-roles.json`, `inventory.json`) and
   `DISASTER-CARD.md`. `README.md` indexes every file; `00-START-HERE.md` is
   the compressed orientation page.
2. **Homelab skill (AI-facing, in the agent config)** - `skill/homelab/`:
   - `llm-entrypoint.md` - cold-start orientation + triage ("something broke")
   - `machines/*.md` - one module per host/service (pi-hub, proxmox, fluffy,
     network, dns, home-assistant, services-lxc, agent-runtime, browse, tv,
     phones, music, media, replica, second-site, vms, netboot, website, ...)
   - `restore/*.md` - rebuild runbooks (pi-hub, proxmox-host, windows-pc,
     linux-host, opencode-sessions)
   - `reference/docs-map.md` - all docs with one-line topics
   - `reference/naming.md` - the name glossary (`pve`, `vm`, `fluffy`, ...)
3. **This map** - the small public file explaining 1 and 2 to any AI, even one
   that cannot see the hub.

## Read order

| Situation | Read |
|---|---|
| Cold start, "something is broken" | the homelab skill's `llm-entrypoint.md` |
| Orient in 2 minutes | `00-START-HERE.md` |
| Need a topic | `README.md` (full index) or `reference/docs-map.md` |
| Everything is down | `DISASTER-CARD.md` |
| A specific machine | `machines/<host>.md` |
| Restore / rebuild | `restore/README.md`, then the matching runbook |
| Long-term history | `14-changelog.md` |

## The docs tree by number

- **00-07 orientation** - start page, person profile, network, Pi hub, Proxmox,
  OpenCode VM, FLUFFY, laptops/phones
- **08-13 operations** - services, website, Home Assistant, access/credentials,
  backup+restore, playbooks
- **14-19 posture** - changelog, power/BMC/PDU, status, agentless control,
  device inventory, hub telemetry API
- **20-29 mechanisms** - credential drop, Gemini bridge, house plans, TV,
  pending devices, Android onboarding, cross-OS toolbox, capabilities index,
  Powerwall, netboot
- **30-52 topics** - household/SSO, REA, Thumby, music (+ musicbox, YT Music),
  grab, Fusion MCP, Android MCP, Live TV, Bazarr, replica/failover, retro games,
  service catalog, services hub, monitor, printing, FNB58 app, brain
  (Claude/Gemini front end), Beeper, Android agent VM, Hermes

The README's "Full index" table is authoritative and linted (`docs-lint.py`
fails on rotten references), so trust it over any list here.

## Rules that never change

1. **Secrets** - credentials live in a mode-600 access file and a secrets
   directory. Never print them into chat, pages, commits or logs.
2. **Consent before destructive or costly acts** - deleting data, rebooting a
   host, changing passwords, spending money, sending messages as Adi.
   Prefer reversible steps (snapshot, disable, hide) first.
3. **One change at a time**, then verify.
4. **After structural changes** - add a changelog line and run the hub backup.

5. **Pairing links** - a pairing link connects a browser or app to an
   OpenCode server, and only that server can mint one: run `opencode pair`
   on it (`--url <address>` puts a reachable address in the link, `--remote`
   tunnels it). Links are single-use and expire in 5 minutes. If you cannot
   authenticate to the server, ask for its password or SSH access - never
   scan the network or guess credentials.

## Wiring a machine (one command)

Every OpenCode instance can consume this file; on the hub, wire any machine with:

    python3 /share/tools/ai-map-wire.py            # all known machines
    python3 /share/tools/ai-map-wire.py vm fluffy  # or specific ones
    python3 /share/tools/ai-map-wire.py --file /path/to/opencode.json
    python3 /share/tools/ai-map-wire.py --ssh host:/path/to/opencode.jsonc

It edits the `instructions` array in place (JSONC comments preserved), backs the
file up as `.bak-aimap`, validates the result and is idempotent. A machine becomes
permanent by adding one entry to its `MACHINES` table.

## Keeping this file fresh

Source of truth: `github.com/ServerReset/homelab-ai-map`. Consumers fetch the
raw URL when their config loads. Edit here, never in a consumer's config.
