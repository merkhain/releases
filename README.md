# Merkhain

Durable, private memory for coding agents. Merkhain captures coding sessions,
turns useful findings into project memories, and recalls them in future sessions.
Supports **Claude Code, Codex, OpenCode, and pi** on macOS, Linux and Windows
(Intel/AMD 64-bit and ARM64).

## Download and install

Download the client from the [latest release](https://github.com/merkhain/releases/releases/latest).
Choose `darwin` for macOS, `linux` for Linux or `windows` for Windows, and
`arm64` for Apple Silicon or other ARM computers, or `amd64` for Intel/AMD.
[Verify your archive](#verify-downloads-and-get-support) before extracting it. Unix archives contain a directory; Windows ZIPs have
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

These binaries are not code-signed and not notarized. macOS may show
security warnings. Verify downloads and follow the installation guide before
allowing execution. Back up important data before upgrades. The software is
proprietary.

Releases up to v0.0.11 have no signature. Compare the SHA-256 digest of your
archive with its entry in `SHA256SUMS` of the same release. A checksum detects
a damaged download. It does not prove who published the file.

From v0.0.12, each release has `SHA512SUMS` and `SHA512SUMS.mldsa87.sig`.
`SHA512SUMS` lists the SHA-512 digest of every file of the release and of
`SHA256SUMS`. The `.sig` file is its ML-DSA-87 signature in base64.
`SHA256SUMS` remains for Homebrew, Scoop and WinGet, and the signed list covers
it. The release public key is `release.pub` in this repository and at
<https://merkhain.com/release.pub>. Its SHA-384 fingerprint is in this
repository and on <https://merkhain.com/download>. Get the key from one of
these places and compare the fingerprint with the other before you rely on it.

```text
02809df06d66e72c360a792d8f23df0bf142049b2d8bfcf343134714a0ff10f9d16b0ab5ddd8e380a5e1578d4754fae3
```

Verify with OpenSSL 3.5 or later:

```sh
openssl pkey -pubin -in release.pub -outform DER | openssl dgst -sha384
openssl base64 -d -A -in SHA512SUMS.mldsa87.sig -out SHA512SUMS.sig.bin
openssl pkeyutl -verify -pubin -inkey release.pub -rawin -in SHA512SUMS -sigfile SHA512SUMS.sig.bin
f=merkhain_<ver>_<os>_<arch>.tar.gz
awk -v f="$f" '$2 == f' SHA512SUMS > "$f.sha512"
test -s "$f.sha512" && shasum -a 512 -c "$f.sha512"
```

Set `f` to the name of your archive as it appears in `SHA512SUMS`. The last
command fails when the list has no line for that name or the file is missing.
On Linux, use `sha512sum` in place of `shasum -a 512`. The
[installation guide](https://merkhain.com/docs/install#verify-a-download) has
the steps for each platform.

Report bugs or request features in [Issues](https://github.com/merkhain/releases/issues).
Include your version, OS/architecture, reproduction steps, and sanitized
diagnostics. Never post tokens, keys, raw sessions, memory content, or private
project paths. Report security vulnerabilities privately through
[Security advisories](https://github.com/merkhain/releases/security/advisories/new).

This repository contains distribution and support files only. Source code is
private. GitHub's automatic source archives contain these public files, not the
application source or installable binaries.
