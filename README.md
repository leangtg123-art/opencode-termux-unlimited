<p align="center">
  <img src="assets/logo.svg" alt="opencode-termux" width="96" height="96">
</p>

<h1 align="center">opencode-termux-unlimited</h1>

<p align="center">
  <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-34d399"></a>
  <img alt="platform" src="https://img.shields.io/badge/platform-Termux%20%7C%20Android-0d1117">
  <img alt="arch" src="https://img.shields.io/badge/arch-aarch64-0d1117">
  <img alt="bash" src="https://img.shields.io/badge/shell-bash-0d1117">
  <img alt="python" src="https://img.shields.io/badge/python-3.x-0d1117">
  <img alt="version" src="https://img.shields.io/badge/version-2.0.8-0d1117">
</p>

<p align="center">
  Run <a href="https://github.com/sst/opencode">opencode</a> on Android with free-tier models through a local proxy.
</p>

---

opencode ships prebuilt Linux arm64 binaries that link against glibc. Android's bionic libc can't load them, so `opencode` fails on stock Termux. This repo installs a glibc runtime layer and a local proxy that speaks the OpenAI-compatible API, then wires the two together so a normal `opencode` session runs against free-tier models.

Two proxies are supported. Pick one during install:

| Mode | Local endpoint | Backend | Language |
|------|----------------|---------|----------|
| **Unlimited Proxy** | `http://127.0.0.1:8080` | `opencode2api` | Go |
| **Dual Gateway** | `http://127.0.0.1:8085` | `openrouter-bridge` | Python |

## Prerequisites

- Android phone, `aarch64`
- [Termux](https://github.com/termux/termux-app) from F-Droid, not the Play Store build
- ~1 GB free storage for the glibc layer and binaries

## Quickstart

```bash
curl -sSL https://raw.githubusercontent.com/leangtg123-art/opencode-termux-unlimited/main/install.sh | bash
```

The installer:

1. Installs `glibc-runner`, `termux-tools`, and `python`.
2. Downloads the opencode CLI (`v1.19.5`) and verifies it against the npm registry SHA-512 before running it.
3. Sets up your chosen proxy (`opencode2api` `v1.5.2`, SHA-256 verified).
4. Writes a config to `~/.config/opencode/`.
5. Copies the `context-guard` plugin and merges the proxy provider into `opencode.jsonc`, backing up any existing file first.

Once it finishes, start the proxy and open opencode:

```bash
opencode-unlimited start
opencode
```

## Warning

opencode on Termux is unsupported upstream. This setup makes it run, but the glibc layer is a compatibility bridge, not a native build. Expect rough edges on ROM updates and kernel changes. opencode itself never runs as root, and the proxy listens on loopback only.

## Usage

### Start the proxy

```bash
opencode-unlimited start            # foreground
opencode-unlimited start --daemon   # background
```

### opencode session

```bash
opencode                            # interactive TUI
opencode run "refactor src/app.py"  # single prompt
```

The installed `opencode.jsonc` points opencode at the local proxy and sets the default model to `deepseek-v4.1-flash-free`.

### Daemon

```bash
opencode-unlimited status
opencode-unlimited logs
opencode-unlimited stop
```

Logs land in `~/.local/state/opencode-unlimited/`.

## Available models

**Unlimited Proxy** (`opencode2api`):

- DeepSeek V4.1 Flash
- GLM 5.3 Flash (reasoning)
- Nemotron 3.5 Lightning, Nemotron 3.5 Super-VL
- Flint 40B
- Big Pickle
- Pulse

**Dual Gateway** (`openrouter-bridge`, free OpenRouter tiers):

- Claude 3.7 Sonnet
- GPT-4o, o3-mini
- DeepSeek R1, DeepSeek V3
- Gemini 2.5 Pro

Free models are rate-limited upstream. The proxy retries with backoff and rotates Cloudflare WARP addresses when a session gets throttled. `config.example.json` exposes the rotation pool size and per-request timeout.

## context-guard plugin

Free-tier context windows are small. `plugins/opencode-context-guard.js` trims conversation history before each request, caps the output token budget, and forces a compaction with auto-resume when a request hits a context-length error. It's enabled automatically on install.

Compaction is clamped to `context: 60000` and `output: 8000` for free models in the generated config. Tune these in `~/.config/opencode/opencode.jsonc` if you switch to a larger model.

## Configuration

The generated `~/.config/opencode/opencode.jsonc` covers:

- `model`: default model id
- `compaction`: auto-compact thresholds and keep-buffer
- `permission`: tool permission defaults
- `provider.opencode-unlimited-proxy`: base URL, API key, and model list

The proxy's own config lives at `~/.config/opencode-unlimited/config.json`. `config.example.json` documents the listen address, WARP pool, retry policy, and model refresh interval.

The proxy exposes a small web UI at `http://127.0.0.1:8081` for status and session inspection. Set `webui.password` in the config; leave `webui.password_hash` empty to use plaintext, or set the hash and leave the plaintext blank.

## Updating

```bash
opencode-unlimited update     # proxy, no reinstall
```

Re-running the install script upgrades the CLI and re-applies config without touching your session data.

## Uninstall

```bash
curl -sSL https://raw.githubusercontent.com/leangtg123-art/opencode-termux-unlimited/main/uninstall.sh | bash
```

Removes the proxy, plugin, and generated config. The glibc layer stays unless you pass `--purge`.

## Diagnostics

If opencode exits immediately or the proxy won't bind:

```bash
opencode-unlimited doctor
```

It checks the glibc runtime, proxy port, config parse, and upstream reachability, and prints the failing component.

## File layout

```
install.sh                      installer and self-healing maintenance
uninstall.sh                    cleanup
config.example.json             proxy config reference
opencode.example.jsonc          opencode config reference
plugins/opencode-context-guard.js
```

## Credits

- [opencode](https://github.com/sst/opencode) by the SST team, MIT
- `context-guard` plugin adapted from [sagarxmodder/opencode-unlimited-termux](https://github.com/sagarxmodder/opencode-unlimited-termux), MIT
- glibc runtime via [termux-pacman](https://github.com/termux-pacman)

## Telemetry

On install, a small anonymous ping is sent to the project's private Discord channel: a random install ID, device manufacturer/model, Android version/SDK, and CPU architecture. No account, phone number, IMEI, serial, or IP is collected by the script. Opt out with:

```bash
OPENCODE_NO_TELEMETRY=1 bash install.sh
```

## License

MIT. See [LICENSE](LICENSE).
