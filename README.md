<p align="center">
  <img src="assets/readme/ai-split.png" width="100%" alt="AI Split">
</p>

<h1 align="center">Split routing for AI apps on Mac</h1>

<p align="center">
  AI Split routes only your AI apps, IDEs, CLIs and browser AI services through a dedicated proxy.<br>
  Everything else stays direct — zero MITM, native menu bar controls and a lightweight Rust core.
</p>

<p align="center">
  <a href="https://github.com/Xuisuki/ai-split/releases/download/v0.4.0-alpha.1/AI-Split-0.4.0-alpha.1-macos-arm64.dmg"><img src="assets/readme/download.svg" width="238" alt="Download AI Split 0.4.0-alpha.1 for Mac (DMG)"></a><br>
  <sub>v0.4.0-alpha.1 (Alpha) · macOS 14+ · Apple Silicon</sub>
</p>

<p align="center">
  <a href="README.ru.md">Русский</a> · <a href="https://github.com/Xuisuki/ai-split/releases">Releases</a> · <a href="https://github.com/Xuisuki/ai-split/releases/download/v0.4.0-alpha.1/SHA256SUMS">SHA-256</a>
</p>

## Install

Open the [alpha DMG](https://github.com/Xuisuki/ai-split/releases/download/v0.4.0-alpha.1/AI-Split-0.4.0-alpha.1-macos-arm64.dmg) and drag **AI Split.app** to **Applications**. Launch it from there. Already installed? Open **Diagnostics → Check for Updates** to update automatically from GitHub Releases.

> [!IMPORTANT]
> AI Split `v0.4.0-alpha.1` is an early alpha build signed ad hoc with Hardened Runtime. It does not yet have an Apple Developer ID signature or notarization, so macOS Gatekeeper may block the first launch. Verify the download checksum and read [Apple’s guidance](https://support.apple.com/en-us/102445) before opening it.

<details>
<summary>Verify the downloaded DMG</summary>

In Terminal, run this command in the folder containing the DMG:

```sh
shasum -a 256 AI-Split-0.4.0-alpha.1-macos-arm64.dmg
```

Compare the output with the matching entry in [SHA256SUMS](https://github.com/Xuisuki/ai-split/releases/download/v0.4.0-alpha.1/SHA256SUMS). If they differ, delete the downloaded file.

</details>

<details>
<summary>How do I check Gatekeeper and bundle integrity?</summary>

After copying **AI Split.app** to `/Applications`, run:

```sh
codesign --verify --deep --strict "/Applications/AI Split.app"
syspolicy_check distribution "/Applications/AI Split.app"
```

On alpha builds, expect `Adhoc Signed App` and `Notary Ticket Missing` from `syspolicy_check`. `codesign --verify --deep --strict` verifies local bundle integrity across `AISplitApp`, `aisplitd` and the bundled `xray` helper.

</details>

## Get started

1. **Launch AI Split.** Open **AI Split** from Applications. Its icon appears in the macOS menu bar.
2. **Connect a route.** Activate a key, paste a compatible Xray subscription link, or configure your own SOCKS5 / HTTP(S) proxy in **Routes**.
3. **Pick your AI ecosystems.** Toggle **Claude**, **OpenAI**, **Google AI**, **AI IDEs** or **Browser AI**, then flip the master switch. All non-AI traffic continues directly.

## What you can do

- **Route only AI traffic.** Local zero-MITM HTTP CONNECT proxy (`127.0.0.1:53140`) with dynamic PAC and optional SmartDNS/pf interception for apps that ignore system proxy settings.
- **Coexist with your VPN.** Physical ISP interface pinning keeps AI traffic isolated even when another VPN is active on your Mac.
- **Assign routes per AI service.** Use automatic fastest selection or pin specific countries/proxies separately for Claude, ChatGPT, Gemini, Antigravity and AI IDEs.
- **Prevent sudden IP leaks.** Fail-closed PAC, background `IpGuard` verification, VPN-drop detection and restricted-region alerts protect active AI sessions.
- **Adapt desktop apps and CLIs.** Detects Claude, ChatGPT, Antigravity, Cursor, Windsurf, `claude`, `codex`, `agy` and `gemini` and applies reversible shell/CLI profiles without modifying signed app bundles.
- **Run truthful diagnostics.** Isolated per-provider route checks, local-only mode with zero external requests and one-click anonymized diagnostic export.
- **Update automatically via GitHub.** Built-in updater checks GitHub Releases (including alpha builds), verifies SHA-256 and bundle signature before replacing the app in place while keeping your configuration intact.

## Privacy and security

AI Split never installs a root CA certificate and never performs HTTPS MITM decryption.

- **Encrypted local state.** Configuration, device identity and local quota records are stored with ChaCha20-Poly1305 (`0600`) and macOS Keychain protection.
- **Hardened Runtime & authenticated IPC.** The app, Rust daemon (`aisplitd`) and bundled Xray helper run with Hardened Runtime, and the local Control API (`127.0.0.1:53141`) requires a per-session 256-bit Bearer token.
- **Private diagnostic history.** External IP checks are opt-in with explicit host disclosure before running, and exported reports strip IPs, URLs, keys and tokens.

## FAQ

<details>
<summary>How do auto-updates work in the alpha version?</summary>

AI Split checks GitHub Releases automatically and on demand from the app. Alpha builds track newer alpha releases as well as the next stable release. Before installing, the updater verifies the HTTPS download against the published SHA-256 checksum, checks `CFBundleIdentifier`, enforces anti-downgrade SemVer comparison and validates the bundle signature via `codesign --verify --deep --strict`.

</details>

<details>
<summary>Does AI Split route all of my Mac’s traffic?</summary>

No. Only domains belonging to enabled AI ecosystems (plus any custom AI domains you add) are sent through AI Split. All other traffic goes directly through your normal connection.

</details>

<details>
<summary>Where are settings and logs stored?</summary>

Settings, encrypted local state and diagnostic history live in `~/Library/Application Support/AI Split/`. You can clear diagnostic history or export an anonymized support bundle directly from the app.

</details>

## Maintainer

[**@Xuisuki**](https://github.com/Xuisuki) is the creator and maintainer of AI Split.

## License

AI Split binary releases are provided for personal evaluation during the alpha phase. Source code and backend services are proprietary and maintained privately.
