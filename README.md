<h1 align="center">Code[Proxy]</h1>

<p align="center">
  <b>Claude Code on AWS Bedrock, without the key on every machine.</b><br>
  A local macOS proxy that holds your Bedrock credential and gives each client its own token.
</p>

<p align="center">
  <a href="#install"><img src="https://img.shields.io/badge/Install_with-Homebrew-black?style=for-the-badge&logo=homebrew" height="40" alt="Install with Homebrew"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-arm64%20%2B%20x86__64-black" alt="macOS, Apple silicon and Intel">
  <img src="https://img.shields.io/badge/data%20collected-none-green" alt="No data collected">
</p>

---

Claude Code is configured with a Code[Proxy] token and a local URL. Code[Proxy] checks that token, swaps in the real
Bedrock key it holds itself, and forwards the request. The AWS credential never reaches the client.

```
Claude Code ──► Code[Proxy] (127.0.0.1:8787) ──► AWS Bedrock
   cp_live_…        check, swap auth               ABSK…
```

## What it does

- **Keeps the key in one place.** Only Code[Proxy] holds the Bedrock key; clients hold revocable tokens, stored as
  SHA-256 hashes.
- **A byte pipe, both ways.** Nothing is buffered or rewritten, so streaming arrives as it's generated, and pressing
  Esc in Claude Code stops Bedrock billing.
- **New models work on day one.** Model IDs pass through unchanged.
- **Cost per machine.** `codeproxy cost` reports usage and spend per client token.

## Install

```sh
brew install miguelriotinto/codeproxy/codeproxy
codeproxy init --label <name>   # prints a token and the config lines to add
codeproxy check                 # verifies the config, the port and Bedrock
brew services start codeproxy
```

Put the lines `init` prints in `~/.config/codeproxy/env` (mode 0600). Then point Claude Code at the proxy:

```sh
export CLAUDE_CODE_USE_BEDROCK=1
export ANTHROPIC_BEDROCK_BASE_URL=http://127.0.0.1:8787/us-east-1
export AWS_BEARER_TOKEN_BEDROCK=cp_live_…
```

The formula installs a prebuilt universal (arm64 + x86_64) macOS binary, published as a release asset on this
repository by Code[Proxy]'s release workflow. Do not edit `Formula/codeproxy.rb` by hand; it is regenerated on every
release.

## Privacy

Code[Proxy] runs on your Mac and talks only to AWS Bedrock in the regions you call. No analytics, no tracking, and
nothing is sent to us. Usage records for `codeproxy cost` stay on your Mac.

## Support

Questions, problems, or ideas? Write to **[miguel.rio.tinto@gmail.com](mailto:miguel.rio.tinto@gmail.com)**, or
[open an issue](https://github.com/miguelriotinto/homebrew-codeproxy/issues/new). Release notes are in
[Releases](https://github.com/miguelriotinto/homebrew-codeproxy/releases).

---

<p align="center">
  <sub>Part of the Code[] family:
  <a href="https://github.com/miguelriotinto/codewhisper-app">Code[Whisper]</a> ·
  <a href="https://github.com/miguelriotinto/CodeRelay">Code[Relay]</a> ·
  <a href="https://github.com/miguelriotinto/homebrew-codeproxy">Code[Proxy]</a> ·
  <a href="https://github.com/miguelriotinto/codemark-app">Code[Mark]</a> ·
  <a href="https://github.com/miguelriotinto/codelock-app">Code[Lock]</a> ·
  <a href="https://github.com/miguelriotinto/codegrid-app">Code[Grid]</a> ·
  <a href="https://github.com/miguelriotinto/codedock-app">Code[Dock]</a></sub>
</p>
