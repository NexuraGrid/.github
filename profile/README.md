# NexuraGrid

Software development, automation and infrastructure from Medellín, Colombia.
We build developer tools that run the same on Linux, macOS and Windows, and the
infrastructure our own projects run on.

🌐 [nexuragrid.com](https://nexuragrid.com) · 📚 [Documentation](https://nexuragridocs.nexuragrid.com)

## Open source

| Project | What it is | Built with |
|---------|------------|------------|
| [**nxgterm**](https://github.com/NexuraGrid/nxgterm) | Fast, configurable terminal emulator for Linux, macOS and Windows | Rust |
| [**ngmux**](https://github.com/NexuraGrid/ng_mux) | Terminal multiplexer: sessions, windows and panes that keep running after you detach; works on Windows too | Go |
| [**CodeNXG**](https://github.com/NexuraGrid/codenxg) | Code editor | Tauri, React, TypeScript |
| [**dotfilesnxg**](https://github.com/NexuraGrid/dotfilesnxg) | One command sets up a machine with our tools and configuration on Linux, WSL and Windows | chezmoi, Lua |
| [**nxgans**](https://nexuragridocs.nexuragrid.com/docs/nxgans/) | Declarative server configuration over SSH, inspired by Ansible: describe the state in YAML, see what differs, fix only that. Linux and Windows hosts, secrets with age, and applies that finish on the host even if your connection drops. *Source code coming soon* | Go |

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
