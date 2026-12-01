<p align="center">
  <img src="https://raw.githubusercontent.com/NexuraGrid/.github/main/profile/assets/banner-v2.webp" alt="NexuraGrid: ngmux, nxgterm and nxgans" width="100%">
</p>

# NexuraGrid

A custom software development business based in Medellín, Colombia. We build software, automation and
infrastructure for companies that need reliable tools to run their operations, and we publish the
developer tools we build along the way.

🌐 [nexuragrid.com](https://nexuragrid.com) · 📚 [Documentation](https://nexuragridocs.nexuragrid.com)

## What we do

| | |
|---|---|
| 💻 **Custom software development** | Software built to measure for each business: web applications, desktop and command-line tools, internal systems, APIs and integrations with the services a company already uses |
| 🤖 **Automation** | Whatever saves a team repetitive work: CI/CD pipelines with GitHub Actions, scripts and code-based automations, scheduled jobs, data syncs between systems, WhatsApp bots for customer service and sales, and [n8n](https://n8n.io) workflows |
| 🖥️ **Infrastructure** | Server setup and administration, containers, deployments, configuration as code, backups and service monitoring |

✅ **Verified by Meta.** NexuraGrid's business portfolio passed Meta's business verification in
November 2026.

**Next step:** becoming a **Meta Tech Provider**, so we can build and run WhatsApp Business Platform
solutions for our clients directly.

## Open source

| Project | What it is | Built with |
|---------|------------|------------|
| [**nxgterm**](https://github.com/NexuraGrid/nxgterm) | Fast, configurable terminal emulator for Linux, macOS and Windows | Rust |
| [**ngmux**](https://github.com/NexuraGrid/ng_mux) | Terminal multiplexer: sessions, windows and panes that keep running after you detach; works on Windows too | Go |
| [**CodeNXG**](https://github.com/NexuraGrid/codenxg) | Code editor | Tauri, React, TypeScript |
| [**dotfilesnxg**](https://github.com/NexuraGrid/dotfilesnxg) | One command sets up a machine with our tools and configuration on Linux, WSL and Windows | chezmoi, Lua |
| [**nxgans**](https://github.com/NexuraGrid/nxgans) | Declarative server configuration over SSH, inspired by Ansible: describe the state in YAML, see what differs, fix only that. Linux and Windows hosts, secrets with age, and applies that finish on the host even if your connection drops. [Documentation](https://nexuragridocs.nexuragrid.com/docs/nxgans/) | Go |

Each project installs with one command (`curl ... | sh` or `irm ... | iex`); see its README. nxgans has its own
[install guide](https://nexuragridocs.nexuragrid.com/docs/nxgans/install/).

## How we work

- **Cross-platform from day one.** Our tools target Linux, macOS and Windows from a single codebase.
- **Tests first.** A change starts with a test that fails, then the code that makes it pass.
- **Verified on real machines.** Before a feature ships, it is run against real hosts, not only in CI.
- **Small, reviewable pull requests** with [Conventional Commits](https://www.conventionalcommits.org)
  and the checks that were run written in the description.
- **Verified downloads.** The installers of nxgterm and ngmux check every download against the release's
  SHA-256 sums before installing it.
- **Docs ship with the code.** A new flag, command or message comes with its documentation.

## Get in touch

Questions or ideas: open an issue in the project's repository, or reach us through
[nexuragrid.com](https://nexuragrid.com).
