# NodeAxe

**Open Bitcoin infrastructure · Self-hosted mining · Practical education**

**Build. Mine. Verify. Learn.**

NodeAxe is a developing ecosystem for people who want to understand and operate their own Bitcoin infrastructure. Our work spans Bitcoin full nodes, open-source ASIC miners, telemetry dashboards, cooling and hardware accessories, and hands-on STEM education.

> **Project status:** Active development. This repository is currently a documentation and project hub, **not** a supported installer or production-ready release.

## What we're building

- **Sovereign Node:** Self-hosted Bitcoin Core infrastructure and local solo-mining integrations.
- **Command Center:** Multi-location mining telemetry spanning Bitcoin nodes, Bitaxe/AxeOS, Avalon, GPU rigs, and pool metrics.
- **Open hardware R&D:** 3D-printed stands, cooling accessories, and miner experimentation.
- **Education:** Accessible lessons on Bitcoin, entropy, proof-of-work, and self-custody.

## Architecture

NodeAxe Command Center is a working prototype for monitoring miners at one or more sites. It can run on a separate monitoring computer. Hosting it on the NodeAxe Sovereign Node & Home Server is planned. Bitcoin Core and mining services operate independently of the dashboard.

See [Architecture](docs/ARCHITECTURE.md) and [Roadmap](docs/ROADMAP.md).

## Reading a miner's last report

![Example data for Miner A. At 10:00 it reports 1.20 TH/s. At 10:10 its last report still says 1.20 TH/s, and its current hashrate is unknown.](docs/images/command-center-example.png)

At 10:00, fictional Miner A reports **1.20 TH/s** (trillion hashes per second). By 10:10, ten minutes have passed without another reading. The last report still tells you what the miner was doing at 10:00. Its current speed and whether it is still mining are unknown.

## Getting started

**No public production installer is available yet.** The historical `nodeaxe_setup.sh` is an unsupported prototype and **must not be run**. It contains legacy hardcoded sample RPC credentials; if those were used on a real node, rotate them. Git history may retain older content.

For now, explore the documentation, open an issue with feedback, or follow development progress.

## Open source and contributions

See [Contributing](CONTRIBUTING.md) and [Security](SECURITY.md). A repository-wide license has **not yet been selected**; do not assume the project code or designs are licensed for reuse until applicable licenses are published. Third-party upstream projects retain their own licenses.

## Links

- [NodeAxe website](https://nodeaxe.com)
- [Project roadmap](docs/ROADMAP.md)
- [Report security concerns](SECURITY.md)

**NodeAxe — Open by design. Verify everything.**
