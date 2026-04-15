---
summary: "Branch-only notes for a dedicated T-Claw mentorship lab, evidence plan, and TSP SDK findings"
read_when:
  - You want a branch-only note describing the T-Claw mentorship prep environment
  - You need a concise record of the lab architecture, evidence, and next TEA/TSP work
title: "T-Claw Lab Prep"
sidebarTitle: "T-Claw Lab Prep"
---

# T-Claw Lab Prep

<Note>
This page is branch-only documentation for the `lfx-tclaw` branch. It summarizes mentorship prep work and is not intended as upstream product documentation.
</Note>

## Goal

This lab was built to satisfy the T-Claw mentorship prerequisites in a dedicated unsafe environment:

- Build and run OpenClaw from source.
- Harden the environment using the official security guidance.
- Connect a real messaging surface.
- Capture terminal, runtime log, and chat evidence.
- Validate hands-on familiarity with the upstream TSP SDK.

## Lab architecture

- Dedicated Proxmox VM for OpenClaw / T-Claw testing only.
- Isolated lab subnet behind an internal OPNsense VM.
- Tailscale-only administration.
- OpenClaw gateway bound to loopback.
- Telegram bot used as the real messaging surface.
- MiniMax configured as the model provider.

## Security choices

- No personal or private data stored on the lab VM.
- No public port forwarding.
- Control UI kept local-only.
- `tools.elevated` disabled.
- `openclaw security audit --deep` reduced to `0 critical` findings.
- Source changes validated in a dedicated fork branch instead of modifying a daily-driver environment.

Related docs: [Security](/gateway/security), [Setup](/start/setup), [Linux Server](/vps).

## OpenClaw proof

- Built OpenClaw from source in the lab.
- Started the gateway successfully.
- Connected Telegram and verified message flow.
- Captured terminal transcript, running gateway log, and Telegram screenshot evidence.
- Forked OpenClaw, created `lfx-tclaw`, added a small banner marker, rebuilt, and verified the modified build.

## TSP SDK findings

- Cloned `openwallet-foundation-labs/tsp`.
- Initial `cargo test` failed on current `main` because `didwebvh-rs` pulled `multihash`, which required yanked `core2 = "^0.4.0"`.
- Local workaround:
  - Bump `didwebvh-rs` from `=0.1.10` to `=0.1.17`.
  - Patch `core2` from `technocreatives/core2`.
- After patching:
  - `cargo test` passed for `tsp_sdk`.
  - `cargo install --path examples --bin tsp` succeeded.
  - `tsp --help` and `tsp --version` succeeded.

This is recorded as lab evidence and investigation context, not as a proposed upstream release policy.

## Evidence package

- Public branch note lives here.
- Private evidence bundle stays outside git and includes transcripts, runtime logs, and screenshots.
- Token-bearing files and chat screenshots stay out of the repo.

## Next TEA and TSP work

1. Map TSP identities and relationships onto OpenClaw agent, operator, and channel boundaries.
2. Define a minimal reusable adapter layer that can be reused by non-OpenClaw agents.
3. Attach signed or verifiable metadata to agent actions and channel events.
4. Keep the deployed demo on a real channel such as Telegram, with Discord optional after the baseline is stable.
