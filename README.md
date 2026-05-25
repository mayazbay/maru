# Maru Analytics

> Maru Analytics is the Astana Hub operating vehicle for the Satory / KEONA program — a 50/50 JV between Satory Company LTD and KeyHorse for VMS / AI analytics. This repo is the brand-level landing page. The actual products live in sister repos.

## Products

| Repo | Visibility | What it is |
|---|---|---|
| [nous-ai](https://github.com/mayazbay/nous-ai) | public | Doctrine substrate — skills (Karpathy/Tan/Finn pattern), laws, concepts, methodology specs, system architecture, tools. The brain every agent reads. |
| [nous-agaas-private](https://github.com/mayazbay/nous-agaas-private) | private | Operational mirror — full canonical including legal, tenants, raw inbox, handoffs. Auto-synced every ~10 min from the Mac/Air vault. |
| [apk-status-bot](https://github.com/mayazbay/apk-status-bot) | private | Camera-fleet status bot — production code for the APK fleet operations. |
| [gbrain](https://github.com/mayazbay/gbrain) | public | Garry Tan's Opinionated OpenClaw/Hermes Agent Brain — the memory layer Nous AGaaS runs on. |
| **maru-vms** | _(planned)_ | The actual VMS product — Maru's flagship. Will live at `maru-analytics/maru-vms` once the org is created. |

## Architecture

```
Mac vault ↔ Air-wiki ↔ VPS bare (canonical, full content)
                            │
                            ├── nous-ai            (PUBLIC mirror, scanner-gated)
                            ├── nous-agaas-private (PRIVATE mirror, auto-sync)
                            └── product repos      (one per product, multi-repo)
```

Pattern follows Garry Tan's multi-repo organization (40+ repos under one brand, hub-and-spoke coordination) plus Nate B. Jones' narrative-coherence-at-the-landing-page (one repo as the "what's in this brand" entry point).

## How agents read this brain

- **Codex / Opus / Claude Code / Copilot / future**: clone `nous-ai` for doctrine. Each skill is a `SKILL.md` under `pages/skills/`. The RESOLVER at `pages/skills/_gbrain/RESOLVER.md` maps triggers → skills.
- **OpenBrain (Nate B. Jones)**: integrates via the OB1 memory layer — see [NateBJones-Projects/OB1](https://github.com/NateBJones-Projects/OB1).
- **GBrain (Garry Tan)**: persistent knowledge base — see [garrytan/gbrain](https://github.com/garrytan/gbrain).

## Safety boundary

The scanner at [`nous-ai/tools/scan_credentials.py`](https://github.com/mayazbay/nous-ai/blob/main/tools/scan_credentials.py) is the mechanical gate that prevents credentials from reaching any public repo. Three layers: pre-commit hook on the canonical, sync-wrapper gate, CI on the public side.

See the spec: [`SPEC-NOUS-PUBLIC-PRIVATE-SPLIT-2026-05-20`](https://github.com/mayazbay/nous-ai/blob/main/pages/specs/2026-05-20-nous-public-private-split.md) and the doctrine: [`substrate-split-mirroring v1.0.0`](https://github.com/mayazbay/nous-ai/blob/main/pages/skills/substrate-split-mirroring/SKILL.md).

## Org migration TODO

This repo currently lives under [`mayazbay`](https://github.com/mayazbay) (personal account). The next step is to create the `maru-analytics` GitHub Organization and transfer all 5 repos into it. After transfer, GitHub auto-redirects old URLs, but the cleaner branding lives at `github.com/maru-analytics`.

**To finish (~60 seconds of UI clicks):**

1. github.com → top-right `+` → New organization → choose Free tier → name `maru-analytics`
2. For each of: `nous-ai`, `nous-agaas-private`, `apk-status-bot`, `gbrain`, `maru` — Settings → General → Transfer ownership → `maru-analytics`
3. After transfer, every existing clone (Mac, Air, contributors') keeps working because GitHub redirects old URLs automatically. We can optionally run `git remote set-url` to make the new URLs canonical.

## Status

- 2026-05-20 — brand landing seeded
- _(awaiting)_ — `maru-analytics` GitHub Organization created
- _(awaiting)_ — repos transferred under the org
- _(awaiting)_ — `maru-vms` product repo created when the VMS code lands
