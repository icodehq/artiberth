<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/artiberth-wordmark-dark.svg">
    <img src=".github/assets/artiberth-wordmark-light.svg" alt="Artiberth" width="340">
  </picture>
</p>

<p align="center">
  <strong>The open, self-hostable alternative to Claude Explore — in design.</strong><br>
  A registry and runtime for AI-native apps — version, sign, install, update across any agent.
</p>

<p align="center">
  <img alt="Status: pre-alpha" src="https://img.shields.io/badge/status-pre--alpha-E24A70">
  <a href="#license-and-trademarks"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-101418"></a>
</p>

---

Agents can build software. **Artiberth is being built to give that software a name, a version, a signature, and an update path** — without locking it to one vendor.

Artifacts are the new unit of software: a dashboard, an internal tool, a document, a workflow, a small app. Today they live in chat threads and local folders. They are copied by hand, never update, and cannot be audited. Git versions the source; nothing versions the app a teammate installed.

Artiberth is being designed as the missing distribution layer:

- an **open manifest** for every artifact,
- a **registry** with public and private sources,
- a **runtime** that installs and updates artifacts safely,
- and **clients** — web, agent-native, and CLI — designed to work across coding agents.

## Project status

Artiberth is a **design draft, not a working product**. This repository currently contains the brand, this README, and the v0 manifest schema. There is no CLI, registry, or runtime yet. Everything below describes the intended contract; commands, interfaces, and comparisons are targets for 0.1, not shipped behavior.

Star or watch the repo to follow the first build.

## Contents

- [Project status](#project-status)
- [The problem](#the-problem)
- [Looking for a Claude Explore alternative?](#looking-for-a-claude-explore-alternative)
- [The model](#the-model)
- [Interfaces](#interfaces)
- [Target quickstart](#target-quickstart)
- [Manifest](#manifest)
- [Why now](#why-now)
- [Who it is for](#who-it-is-for)
- [Open by design](#open-by-design)
- [How it compares](#how-it-compares)
- [Roadmap](#roadmap)
- [Design partners](#design-partners)
- [Contributing](#contributing)
- [Security](#security)
- [License and trademarks](#license-and-trademarks)

## The problem

An agent can now produce a working internal tool in minutes. Getting that tool to the next person is still broken:

- **It lives in the chat.** The artifact is a message, a link, or a file on one laptop.
- **It is copied, not installed.** “Make your own” creates a detached copy. The copy never receives the next version.
- **It has no distributable version.** Git history exists for source, but an installed artifact has no `name@version`, no lockfile, and no update channel.
- **It cannot be trusted.** No signature, no publisher identity, no declared capabilities, no audit trail.
- **It is locked to one host.** The same artifact cannot move between Claude Code, Codex, Cursor, or a self-hosted environment.

The result is shadow software: useful, invisible, and unmaintained.

## Looking for a Claude Explore alternative?

Claude Explore makes artifacts discoverable and shareable inside Claude. It is a good first step. Artiberth is being designed to provide the layer it does not:

- **Private registries** your team controls.
- **Signed, versioned artifacts** with a lockfile.
- **An update channel** for installed copies — not just a copy that never changes.
- **Cross-agent install** across Claude Code, Codex, Cursor, and self-hosted runtimes.
- **An open spec and runtime** you can self-host.

Artiberth is not a Claude clone and is not affiliated with Anthropic. Claude is a trademark of Anthropic.

## The model

The intended model treats an artifact as **software**, not a chat attachment.

```
agent ──writes──▶ artifact folder ──publish──▶ registry
                                                  │  signed · versioned · immutable
                                                  ▼
user  ◀── install · pin · update ───────────  runtime
```

1. **Manifest** — declare the entry point, version, capabilities, permissions, publisher, and integrity.
2. **Registry** — store immutable versions; sign them; resolve `name@version`; keep a lockfile.
3. **Runtime** — run artifacts on isolated origins, expose only the capabilities they declared, and update them deliberately.
4. **Clients** — a web registry, an agent skill/MCP server, and a CLI for creators and CI.

The public registry will be open. Private registries and the runtime will be self-hostable. The same artifact is designed to work across agents.

## Interfaces

In the target design, Artiberth is a registry first. The CLI is one client, not the front door.

### Web registry

Browse, search, install, update, and manage permissions in the browser.

- **Public registry:** discover artifacts, read the manifest, check the publisher, install.
- **Private registry:** your team’s artifacts, visible only to your organization.
- **Install page:** open the artifact in Claude, Codex, or Cursor, or install it into the Artiberth runtime.
- **Updates:** see available versions, pin one, or follow a channel.

> The web registry is planned as the primary surface for 0.1.

### Agent-native

A skill and an MCP server will let people install without a terminal:

> “Install @acme/invoice-dashboard for me.”

The agent will resolve the version, show the declared capabilities and permissions, and install it. Designed to work in Claude Code, Codex, Cursor, and any MCP-capable agent.

### CLI

For creators, CI, and platform teams. The following commands are the target interface; nothing is published yet. Names and flags may change before 0.1.

```bash
npm install -g @artiberth/cli

artiberth init                  # create artiberth.json for an artifact folder
artiberth publish               # sign and publish a version
artiberth install @acme/invoice-dashboard
artiberth install @acme/invoice-dashboard@1.2.0
artiberth update                # update within the lockfile
artiberth verify                # check publisher and integrity
```

## Target quickstart

These flows are not available yet. They describe the intended 0.1 experience.

**If you use artifacts:** open the registry, pick an artifact, and install it — or ask your agent to install it by name. No terminal required.

**If you create artifacts:** publish from your agent (“publish this as @team/report”) or from the CLI.

**If you run a team:** create a private registry, invite your team, and set who can publish and install.

## Manifest

The intended manifest is `artiberth.json` at the artifact root:

```json
{
  "$schema": "https://raw.githubusercontent.com/icodehq/artiberth/main/schema/artiberth-v0.json",
  "name": "@acme/invoice-dashboard",
  "version": "1.2.0",
  "entry": "index.html",
  "description": "Invoice dashboard for the revenue team",
  "capabilities": ["db", "sample"],
  "permissions": {
    "network": ["api.acme.com"],
    "files": "read"
  },
  "publisher": "acme",
  "channel": "stable",
  "integrity": "sha256-..."
}
```

The manifest will be the contract. It will say what the artifact is, what it may touch, who published it, and which bytes are expected. The registry will sign it; the runtime will enforce it.

The schema lives in this repository at [`schema/artiberth-v0.json`](schema/artiberth-v0.json); the `$schema` URL points to the raw file on GitHub.

The filename is intentionally brand-specific: Artiberth stewards the format, while the specification and conformance tests will be open for anyone to implement.

## Why now

Three things changed in the last cycle:

- **Artifacts became apps.** Claude Explore, Apps SDK, and MCP made the artifact a runnable surface with shared data, model calls, and desktop installation.
- **Distribution stayed single-vendor.** The platform answer is still “make a copy.” That works for a demo; it fails for a team.
- **Teams use multiple agents.** Two to five coding agents per team is normal. The artifacts pile up across chats, drives, and laptops with no neutral place to land.

The missing layer is not another creation surface. It is **distribution**: versions, signatures, private registries, permissions, and updates that work across agents.

## Who it is for

Artiberth has three users, and they are not the same person:

- **Users** — PMs, ops, analysts, support leads — browse, install, and update artifacts. They should never need a terminal.
- **Creators** — platform engineers, technical PMs, DevEx — publish and maintain artifacts from their agent or CI.
- **Buyers** — platform/DevEx leads and security — own the private registry, permissions, and audit.

We are targeting **platform and developer-experience teams** at 100–2,000-person companies where:

- 50+ engineers use Claude Code, Codex, Cursor, or similar agents;
- 20+ internal artifacts have already accumulated;
- five or more people create artifacts;
- security has started asking who can access them, what data they touch, and where the audit log is.

They are the accidental maintainers of shadow AI apps. They need a registry, not another builder.

## Open by design

Artiberth is designed as an open ecosystem, not a hosted store with an API:

- **Open manifest and registry protocol.** Anyone will be able to implement a compatible registry or runtime.
- **Open CLI and runtime.** They will be Apache-2.0; self-host or use the hosted service.
- **Public and private registries.** Teams will be able to keep artifacts internal; the public registry is designed to federate.
- **Open specification, Artiberth-led.** Artiberth stewards the manifest and registry spec. The specification and conformance tests will be open; anyone can implement a compatible registry or runtime.
- **Portable artifacts.** Leaving a host will not mean leaving your artifacts.

The planned business model is open-core: the interfaces and core tools will be open; the hosted registry, enterprise controls, verification, and support will be paid.

## How it compares

If you are evaluating an open-source Claude Explore alternative, this is the intended difference. It compares the design, not a shipped product.

| | Claude Explore (beta) | npm | Artiberth (planned) |
|---|---|---|---|
| **Unit** | Artifact | Package | Runnable artifact |
| **Versioning** | Platform history | semver + lockfile | semver + lockfile + signature |
| **Install surface** | Web + copy | CLI | Web + agent + CLI |
| **Update** | Copies do not update | Yes | Yes, with channels |
| **Private registry** | Organization page | Paid | Open + self-host |
| **Cross-agent** | No | N/A | Yes |
| **Self-host** | No | Partial | Yes |

Artiberth is not planned as an app store with payments, and it is not a Claude clone. It is intended to be the neutral distribution layer that the first generation of artifact platforms left out.

## Roadmap

- **0.1 — Contract and private registry.** Manifest spec, private registry web app, agent skill/MCP install, CLI publishing, signatures, lockfile.
- **0.2 — Adapters and updates.** Claude Code, Codex, and Cursor adapters; update channels; permissions.
- **0.3 — Public registry.** Search, verified publishers, install pages.
- **0.4 — Enterprise.** SSO/SCIM, audit, policy, self-hosted deployment.
- **1.0 — Federation.** Multiple registries, portable identity, optional payments.

Dates are intentionally omitted. The order is the commitment.

## Design partners

We plan to work with **10 design partners** with 20+ internal artifacts and more than one coding agent in use. Design partners will get early access to the private registry, the admin console, and direct influence over the spec. You do not need to move all your artifacts at once.

Open an issue titled **“Design partner: &lt;company&gt;”** or start a discussion with the artifact you most wish had a version and an update path.

## Contributing

- Read the planned manifest and registry contract in this README before proposing a change.
- When the CLI is available, try it against a real artifact and file what broke.
- Planned good first issues: manifest validators, registry conformance tests, agent adapters, and runtime sandbox tests.
- Keep the interface small. Every field added to the manifest is a compatibility burden for every registry and runtime.

## Security

Artifacts execute code. The planned runtime will treat them as untrusted by default:

- isolated origins per artifact;
- declared capabilities and explicit permission prompts;
- signed releases and integrity checks;
- a runtime that will be self-hostable and auditable.

Do not install artifacts from publishers you do not trust. Report vulnerabilities through the repository’s **Security Advisories** tab. Do not open a public issue for a vulnerability.

## License and trademarks

- **This repository** — README, brand assets, and documentation: Apache-2.0. See [LICENSE](LICENSE).
- **Specification:** not yet published. When it is, it will carry its own license; no specification is available today.

Artiberth is an independent project. It is not affiliated with, endorsed by, or connected to Anthropic. Claude is a trademark of Anthropic. Product names are used only to describe compatibility or comparison.

---

<p align="center"><strong>The b is the berth.</strong><br>
A berth for every AI-native app.</p>
