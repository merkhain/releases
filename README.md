# Merkhain

Durable, private memory for coding agents. Merkhain captures coding sessions,
turns useful findings into project memories, and recalls them in future sessions.
Supports **Claude Code, Codex, OpenCode, and pi** on macOS, Linux and Windows
(Intel/AMD 64-bit and ARM64).

## Download and install

Download the client from the [latest release](https://github.com/merkhain/releases/releases/latest).
Choose `darwin` for macOS, `linux` for Linux or `windows` for Windows, and
`arm64` for Apple Silicon or other ARM computers, or `amd64` for Intel/AMD.
Download `SHA256SUMS` alongside your archive and verify its SHA-256 digest
before extracting it. Unix archives contain a directory; Windows ZIPs have
`merkhain.exe` at the top. Put the binary on your PATH. Linux users can also install the `.deb` or `.rpm` package.

Install with Homebrew:

```sh
brew install merkhain/tap/merkhain && merkhain setup
```

Install with Scoop on Windows:

```powershell
scoop bucket add merkhain https://github.com/merkhain/scoop-bucket
scoop install merkhain/merkhain
```

Or with WinGet on Windows, from Merkhain's own source. Add the source once, in
a terminal run as administrator, then install from it:

```powershell
winget source add --name merkhain --arg https://merkhain.com/winget --type Microsoft.Rest
winget install Merkhain.Merkhain --source merkhain
```

Run `merkhain version` to check the installed version.
[Detailed installation and service instructions](https://merkhain.com/docs/install).
For the separate relay distribution, see [self-hosting](https://merkhain.com/self-hosting).

## First setup

Run `merkhain setup` to start the per-user service and open My Memory. Review the provider, model, agent connections, saved memory stores and recent sessions. Select **Apply setup** to save your choices. The provider receives the selected sessions and may charge for usage.

If you received a team invitation, open **Join the team** on the computer you want to connect. Sign in and finish setup in that tab, preview the team and confirm **Join team**. You choose which projects to share after joining.

## Verify downloads and get support

These binaries are **unsigned and not notarized**. macOS may show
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
