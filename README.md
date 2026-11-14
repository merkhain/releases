# Merkhain

Durable, private memory for coding agents. Merkhain captures coding sessions,
turns useful findings into project memories, and recalls them in future sessions.
Supports **Claude Code, Codex, OpenCode, and pi** on macOS, Linux, and Windows
(Intel/AMD 64-bit and ARM64).

## Download and install

Download the early beta from [Releases](https://github.com/merkhain/releases/releases).
Choose `darwin` for macOS, `linux`, or `windows`, and `arm64` for Apple Silicon
or other ARM computers, or `amd64` for Intel/AMD. Download `SHA256SUMS` alongside
your archive and verify its SHA-256 digest before extracting it. Unix archives
contain a directory; Windows ZIPs contain `merkhain.exe` at the root. Put the
binary on your PATH. Linux users can also install the `.deb` or `.rpm` package.

Once the first release is published, package-manager installation is:

```sh
brew install merkhain/tap/merkhain
```

```powershell
scoop bucket add merkhain https://github.com/merkhain/scoop-bucket
scoop install merkhain/merkhain
```

Run `merkhain version` to check the installed version.
[Detailed installation and service instructions](https://merkhain.com/docs/install).
WinGet registry submission and public relay binaries are not part of this beta.

## First setup

Run `merkhain serve local`, then run `merkhain ui` in another terminal to open
My Memory. In **Settings → Memory & recall → Creating memories**, choose a
memory creation provider and model, review changes, and save. You can use an
existing Claude Code or Codex login, or a compatible local model endpoint.
Provider usage and charges are separate; the selected provider receives captured
session content. No automatic memories are created until a provider is selected.

In **Settings → Agent integrations**, connect your agent and follow the restart
and trust instructions. Start a fresh coding session, then check Status and your
project's memories. Personal sync and team sharing are optional.

- [First useful memory walkthrough](https://merkhain.com/docs/quickstart)
- [Public documentation](https://merkhain.com/docs/)
- [Privacy and security boundaries](https://merkhain.com/docs/security)
- [Provider configuration](https://merkhain.com/docs/providers)

## Early beta limitations and support

These binaries are **unsigned and not notarized**. macOS and Windows may show
security warnings. Verify downloads and follow the installation guide before
allowing execution. SHA-256 checksums detect corruption; they are not signatures.
Back up important data before upgrades. The software is proprietary.

Report bugs or request features in [Issues](https://github.com/merkhain/releases/issues).
Include your version, OS/architecture, reproduction steps, and sanitized
diagnostics. Never post tokens, keys, raw sessions, memory content, or private
project paths. Report security vulnerabilities privately through
[Security advisories](https://github.com/merkhain/releases/security/advisories/new).

This repository contains distribution and support files only. Source code is
private. GitHub's automatic source archives contain these public files, not the
application source or installable binaries.
