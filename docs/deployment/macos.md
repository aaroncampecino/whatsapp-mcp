# macOS Deployment Guide

Complete, self-contained guide for deploying `whatsapp-mcp` on macOS (Apple
Silicon `arm64` or Intel `x86_64`), from installing the binary and creating
`config.yaml` to running the `launchd` user agent and connecting AI clients
over MCP.

## 1. Prerequisites

- **macOS** on Apple Silicon (`arm64`) or Intel (`x86_64`).
- **A WhatsApp account** on your phone (iOS or Android).
- **FFmpeg (_optional_):** Needed only if you want `send_audio_message` to
  convert non-Opus audio (such as `.mp3` or `.wav`) into WhatsApp voice notes:

  ```zsh
  brew install ffmpeg
  ```

- **Build toolchain (_only if building from source_):** Xcode Command Line
  Tools (`xcode-select --install`) and [Rust (`rustup`)](https://rustup.rs).

## 2. Install `whatsapp-mcp`

One binary (`whatsapp-mcp`) runs the linker, the bridge, the service manager,
and the MCP server.

### Option A: Download a Pre-Built Release Binary (Recommended)

Check your Mac's architecture:

```zsh
uname -m
```

- `arm64` (Apple Silicon) uses `whatsapp-mcp-aarch64-apple-darwin`
- `x86_64` (Intel) uses `whatsapp-mcp-x86_64-apple-darwin`

Download the matching binary and `SHA256SUMS` from the
[GitHub Releases](https://github.com/erwinvaneijk/whatsapp-mcp/releases) page,
verify the checksum, and install it to `~/.local/bin`:

```zsh
mkdir -p ~/.local/bin
cd /tmp

# Replace VERSION with the latest release tag (e.g. v1.5.0)
VERSION="v1.5.0"
case "$(uname -m)" in
  arm64)  ARCH="aarch64" ;;
  x86_64) ARCH="x86_64" ;;
esac
ASSET="whatsapp-mcp-${ARCH}-apple-darwin"

curl -fLO "https://github.com/erwinvaneijk/whatsapp-mcp/releases/download/${VERSION}/${ASSET}"
curl -fLO "https://github.com/erwinvaneijk/whatsapp-mcp/releases/download/${VERSION}/SHA256SUMS"

shasum -a 256 -c SHA256SUMS --ignore-missing
mv "${ASSET}" ~/.local/bin/whatsapp-mcp
chmod +x ~/.local/bin/whatsapp-mcp
```

> **Note:** If you downloaded the binary with a web browser instead of `curl`
> and macOS Gatekeeper blocks it, clear the quarantine attribute after checking
> the SHA-256 hash:
>
> ```zsh
> xattr -d com.apple.quarantine ~/.local/bin/whatsapp-mcp
> ```

Ensure `~/.local/bin` is on your `PATH` (add
`export PATH="$HOME/.local/bin:$PATH"` to `~/.zshrc` and run
`source ~/.zshrc`), then verify:

```zsh
whatsapp-mcp --version
```

### Option B: Build from Source

```zsh
git clone https://github.com/erwinvaneijk/whatsapp-mcp.git
cd whatsapp-mcp
cargo build --release
mkdir -p ~/.local/bin
cp target/release/whatsapp-mcp ~/.local/bin/whatsapp-mcp
whatsapp-mcp --version
```

## 3. Create and Secure `config.yaml`

Both `whatsapp-mcp bridge` and `whatsapp-mcp serve` read settings from
`~/.config/whatsapp-mcp/config.yaml` (or the path in `WHATSAPP_MCP_CONFIG`).
Environment variables override values in the file, **except** when running via
`whatsapp-mcp service`: the `launchd` agent reads only `config.yaml` (and
`WHATSAPP_MCP_CONFIG` if set at install time).

### Generate a Bridge Token

The bridge requires a shared secret (`bridge_token`) of at least 32 characters
to authenticate requests from `whatsapp-mcp serve`:

```zsh
head -c 32 /dev/urandom | base64
```

Copy the generated string for the next step.

### Write `~/.config/whatsapp-mcp/config.yaml`

Create the folders and lock down file permissions. On macOS, `bridge` and
`serve` **refuse to start** if group or other users can read or modify
`config.yaml` (`chmod 600` is mandatory).

```zsh
mkdir -p ~/.config/whatsapp-mcp ~/.local/share/whatsapp-mcp/store ~/whatsapp-outbox
touch ~/.config/whatsapp-mcp/config.yaml
chmod 600 ~/.config/whatsapp-mcp/config.yaml
```

Edit `~/.config/whatsapp-mcp/config.yaml` with your values:

```yaml
# Required: shared secret (at least 32 characters).
bridge_token: "PASTE_YOUR_GENERATED_TOKEN_HERE"

# Loopback address for the bridge HTTP API (default: 127.0.0.1:8080).
# Accepts IP:PORT, [::1]:PORT, localhost:PORT, or a port number alone (e.g. 9090).
bridge_address:

# Folder holding messages.db, session.db, and downloaded media.
# Must be absolute or start with ~/. Leave empty for the default:
# ~/.local/share/whatsapp-mcp/store (or $XDG_DATA_HOME/whatsapp-mcp/store).
store_dir: ~/.local/share/whatsapp-mcp/store

# Only folder send_file and send_audio_message may read from.
# Leave empty to disable sending files.
media_dir: /Users/YOUR_USER/whatsapp-outbox

# Read-only by default (no). Set to yes only if you want AI clients to send,
# react, edit, or delete messages.
full_control: no

# Optional: limit which chats the bridge can send to when full_control is yes.
# Accepts phone numbers with country code or JIDs (groups end in @g.us).
send_allowlist:
  # - 31612345678
  # - "+31 6 8765 4321"
  # - 120363000000000000@g.us

# Write message bodies/senders to logs for debugging (default: no).
log_content: no

# Send security alerts (prompt injection tags, refused sends) to your own
# WhatsApp number (works even with full_control: no).
alert_to_self: no

# Optional: phone number with country code (no leading 0) to link using an
# 8-character pairing code instead of a QR code.
pair_phone:

# Optional: device name shown under WhatsApp > Linked devices (initial link only;
# default: Rust).
device_name:

# Where logs go: stderr (default; written to ~/Library/Logs/whatsapp-mcp/bridge.log
# under launchd), stdout (bridge only; serve refuses stdout), syslog (macOS
# Unified Log), or an absolute / ~/ file path.
log_output: stderr

# text (default) or json (one JSON object per line).
log_format: text

# error, warn, info (default), or debug.
log_level: info
```

> **Note:** Unknown keys in `config.yaml` stop startup with the line number so
> typos cannot fail silently. Quoted and unquoted strings keep their exact text
> (so leading zeros are preserved).

### Complete Settings Reference

| `config.yaml` key | Environment variable | Used by | Default / Notes |
| --- | --- | --- | --- |
| `bridge_token` | `WHATSAPP_BRIDGE_TOKEN` | both | **Required.** Min 32 characters. |
| `bridge_address` | `WHATSAPP_BRIDGE_ADDRESS` | both | `127.0.0.1:8080`. Loopback only. |
| `store_dir` | `WHATSAPP_STORE_DIR` | both | `$XDG_DATA_HOME/whatsapp-mcp/store` or `~/.local/share/whatsapp-mcp/store`. Overridden by `--store`. |
| `media_dir` | `WHATSAPP_MEDIA_DIR` | both | Unset (file sending disabled). |
| `full_control` | `WHATSAPP_FULL_CONTROL` | both | `no` (read-only). Accepts `1`, `true`, `yes`, `on`. Replaces deprecated `read_only` (`WHATSAPP_MCP_READ_ONLY`). |
| `send_allowlist` | `WHATSAPP_SEND_ALLOWLIST` | bridge | Empty (unrestricted when `full_control: yes`). Comma/semicolon/newline-separated in env. |
| `log_content` | `WHATSAPP_LOG_CONTENT` | bridge | `no`. Keeps message bodies out of logs. |
| `alert_to_self` | `WHATSAPP_ALERT_TO_SELF` | bridge | `no`. Sends `security:` alerts to your own WhatsApp number. |
| `pair_phone` | `WHATSAPP_PAIR_PHONE` | bridge | Unset (QR code linking). Country code digits, no leading `0`. |
| `device_name` | `WHATSAPP_DEVICE_NAME` | bridge | `Rust`. Applied on initial link only. |
| `log_output` | `WHATSAPP_LOG_OUTPUT` | both | `stderr`. Options: `stderr`, `stdout` (bridge only), `syslog` (Unified Log), or absolute/`~/` file path. |
| `log_format` | `WHATSAPP_LOG_FORMAT` | both | `text`. Options: `text`, `json`. |
| `log_level` | `WHATSAPP_LOG_LEVEL` | both | `info`. Options: `error`, `warn`, `info`, `debug`. `RUST_LOG` overrides per module. |

To use a custom configuration file path instead of
`~/.config/whatsapp-mcp/config.yaml`, set `WHATSAPP_MCP_CONFIG`:

```zsh
export WHATSAPP_MCP_CONFIG="/Users/YOUR_USER/whatsapp/config.yaml"
```

When `WHATSAPP_MCP_CONFIG` is set, that file **must** exist.

## 4. Link Your WhatsApp Account

Linking must be done interactively in Terminal before installing the `launchd`
service:

```zsh
whatsapp-mcp link
```

(`whatsapp-mcp login` is an alias for `whatsapp-mcp link`.)

### Linking with a QR Code (Default)

1. A QR code is printed to your terminal (`stderr`). Make the terminal window
   larger if the text blocks wrap.
2. On your phone, open **WhatsApp > Linked devices > Link a device** and scan
   the QR code.
3. After connecting, WhatsApp sends your recent chat history in batches.
4. `whatsapp-mcp link` stores the history into `messages.db` and `session.db`
   and **exits automatically** once no new history arrives for 60 seconds.

### Linking with a Pairing Code

If you prefer not to scan a QR code, pass your phone number with country code
(no leading `0`):

```zsh
WHATSAPP_PAIR_PHONE="31612345678" whatsapp-mcp link
```

On your phone, open **WhatsApp > Linked devices > Link a device > Link with
phone number instead** and enter the 8-character code displayed.

The bridge enforces `0700` on the store folder and `0600` on `session.db`,
`messages.db`, and downloaded media.

## 5. Run the Bridge

The bridge must stay running to store incoming messages in `messages.db` and to
handle media downloads, group info requests, and sending for
`whatsapp-mcp serve`.

### Option A: Background `launchd` User Agent (Recommended)

Install and start the LaunchAgent
(`~/Library/LaunchAgents/io.github.erwinvaneijk.whatsapp-mcp.bridge.plist`):

```zsh
whatsapp-mcp service install
whatsapp-mcp service status
```

What `service install` does:

- Verifies the store is already linked (`session.db` exists).
- Verifies `bridge_token` is set in `config.yaml` (shell variables do not reach
  `launchd`).
- Checks that `bridge_address` (default `127.0.0.1:8080`) is free.
- Creates `~/Library/Logs/whatsapp-mcp` with mode `0700` and directs `stderr`
  to `~/Library/Logs/whatsapp-mcp/bridge.log`.
- Writes the plist with `RunAtLoad`, `KeepAlive` (restarts on non-zero exit),
  and `ThrottleInterval: 10`, plus `WHATSAPP_MCP_CONFIG` if set at install time.
- Loads and starts the agent via `launchctl bootstrap`.

#### Inspect Logs and Manage the Service

```zsh
# Check LaunchAgent state and PID
whatsapp-mcp service status

# Follow the default stderr log file
tail -f ~/Library/Logs/whatsapp-mcp/bridge.log

# If you set log_output: syslog in config.yaml, read macOS Unified Logs:
log show --last 1h --predicate 'subsystem == "whatsapp-mcp"'
log stream --predicate 'subsystem == "whatsapp-mcp" AND eventMessage CONTAINS "security:"'

# Restart after changing config.yaml or upgrading the binary
whatsapp-mcp service install

# Stop and remove the LaunchAgent
whatsapp-mcp service uninstall
```

### Option B: Foreground Terminal

Run the bridge directly in a Terminal window:

```zsh
whatsapp-mcp bridge
```

Stop it with `Ctrl+C`. Reading stored messages via `serve` still works while
the bridge is stopped, but new messages will not arrive and `download_media`,
`get_group_info`, and send tools require the bridge to be running.

## 6. CLI Command Reference

| Command | Alias | Flags | Purpose |
| --- | --- | --- | --- |
| `whatsapp-mcp link` | `login` | `--store DIR` | Link WhatsApp via QR or pairing code, store initial history sync, then exit. Does not open the local HTTP API. |
| `whatsapp-mcp bridge` | — | `--store DIR` | Run the WhatsApp bridge in the foreground and serve the local API on `bridge_address`. |
| `whatsapp-mcp service install` | — | `--store DIR` | Install and start `~/Library/LaunchAgents/io.github.erwinvaneijk.whatsapp-mcp.bridge.plist`. Requires a linked store and `bridge_token` in `config.yaml`. |
| `whatsapp-mcp service status` | — | — | Show whether the `launchd` agent is installed and print its state, PID, and last exit code. |
| `whatsapp-mcp service uninstall` | — | — | Boot out and remove the `launchd` agent plist. |
| `whatsapp-mcp serve` | — | `--store DIR`, `--bridge-url URL` | Start the MCP server over `stdio`. Spawned by MCP clients; stdout carries MCP JSON-RPC and stderr carries logs. |
| `whatsapp-mcp --version` | `-V` | — | Print the binary version. |
| `whatsapp-mcp --help` | `-h` | — | Print CLI usage help (works on subcommands too, e.g. `whatsapp-mcp serve --help`). |

Store folder resolution order: `--store DIR` > `WHATSAPP_STORE_DIR` >
`store_dir` in `config.yaml` > `$XDG_DATA_HOME/whatsapp-mcp/store` >
`~/.local/share/whatsapp-mcp/store`.

Bridge URL resolution order for `serve`: `--bridge-url URL` >
`WHATSAPP_BRIDGE_ADDRESS` > `bridge_address` in `config.yaml` >
`http://127.0.0.1:8080/api`.

## 7. Connect AI Clients via MCP

`whatsapp-mcp serve` implements the **local `stdio` MCP transport**. Always use
the **absolute path** to `whatsapp-mcp` in client configs (for example
`/Users/YOUR_USER/.local/bin/whatsapp-mcp`), because macOS GUI apps do not
inherit your `~/.zshrc` `PATH` and launch MCP servers from an arbitrary working
directory.

Confirm your exact binary path first:

```zsh
command -v whatsapp-mcp
```

### Claude Desktop

1. Open (or create)
   `~/Library/Application Support/Claude/claude_desktop_config.json`:

   ```json
   {
     "mcpServers": {
       "whatsapp": {
         "command": "/Users/YOUR_USER/.local/bin/whatsapp-mcp",
         "args": ["serve"]
       }
     }
   }
   ```

2. Fully quit (`Cmd+Q`) and reopen Claude Desktop.
3. Check Claude Desktop's MCP log if needed:

   ```zsh
   tail -f ~/Library/Logs/Claude/mcp-server-whatsapp.log
   ```

### Claude Code

#### Option A: Official Claude Code Plugin

The plugin downloads and verifies the release binary automatically and connects
`whatsapp-mcp serve`:

```zsh
claude plugin install whatsapp-mcp --marketplace erwinvaneijk/whatsapp-mcp
```

Then ask Claude to set up WhatsApp (runs the bundled `whatsapp-setup` skill).
If you already installed the binary and bridge service manually, use Option B
below instead.

#### Option B: Manual MCP Configuration

Register via the Claude Code CLI:

```zsh
claude mcp add whatsapp -- /Users/YOUR_USER/.local/bin/whatsapp-mcp serve
```

Or edit `~/.claude.json` (user scope) or `.mcp.json` (project scope):

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "/Users/YOUR_USER/.local/bin/whatsapp-mcp",
      "args": ["serve"]
    }
  }
}
```

### ChatGPT and OpenAI Codex CLI

**Important limitation for ChatGPT web/desktop connectors:** `whatsapp-mcp
serve` speaks **local `stdio` MCP only** and does not expose an HTTP/SSE
endpoint. ChatGPT's cloud MCP connectors require a remote HTTPS MCP server, so
ChatGPT cannot connect directly to `whatsapp-mcp`.

Two ways to use OpenAI models with `whatsapp-mcp`:

1. **OpenAI Codex CLI (Recommended for OpenAI users):** Codex CLI supports
   local `stdio` MCP servers natively. Register `whatsapp-mcp` via the CLI:

   ```zsh
   codex mcp add whatsapp -- /Users/YOUR_USER/.local/bin/whatsapp-mcp serve
   ```

   Or add it to `~/.codex/config.toml`:

   ```toml
   [mcp_servers.whatsapp]
   command = "/Users/YOUR_USER/.local/bin/whatsapp-mcp"
   args = ["serve"]
   ```

2. **Third-party `stdio`-to-HTTP bridge (_advanced / use with caution_):** If
   you specifically need ChatGPT web connectors, you would have to wrap
   `whatsapp-mcp serve` behind a third-party `stdio`-to-HTTP MCP proxy (such as
   `mcp-proxy` or `supergateway`) and expose it over an authenticated HTTPS
   tunnel. **Security warning:** exposing your personal WhatsApp archive over
   the internet significantly increases risk—keep `full_control: no`, require
   strong authentication on the proxy, and restrict network access.

### Cursor

Add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (workspace), then
restart Cursor:

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "/Users/YOUR_USER/.local/bin/whatsapp-mcp",
      "args": ["serve"]
    }
  }
}
```

### VS Code (GitHub Copilot MCP)

VS Code uses `"servers"` with `"type": "stdio"`. Add to `.vscode/mcp.json`
(workspace) or your user `mcp.json`:

```json
{
  "servers": {
    "whatsapp": {
      "type": "stdio",
      "command": "/Users/YOUR_USER/.local/bin/whatsapp-mcp",
      "args": ["serve"]
    }
  }
}
```

### Windsurf, Roo Code, Cline, and Other `stdio` MCP Clients

Most local MCP clients use the standard `mcpServers` format. To point `serve`
at a non-default config file or pass overrides, add an `"env"` block:

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "/Users/YOUR_USER/.local/bin/whatsapp-mcp",
      "args": ["serve"],
      "env": {
        "WHATSAPP_MCP_CONFIG": "/Users/YOUR_USER/.config/whatsapp-mcp/config.yaml"
      }
    }
  }
}
```

> **Enabling sending:** Both `bridge` and `serve` enforce `full_control`. Set
> `full_control: yes` (and ideally `send_allowlist`) in
> `~/.config/whatsapp-mcp/config.yaml`, restart the bridge with
> `whatsapp-mcp service install`, and restart your MCP client.

## 8. Upgrading and Uninstalling

### Upgrading

1. Download (or rebuild) the new `whatsapp-mcp` binary and replace
   `~/.local/bin/whatsapp-mcp`.
2. Restart the `launchd` agent so it picks up the new binary:

   ```zsh
   whatsapp-mcp service install
   whatsapp-mcp service status
   ```

3. Restart your MCP client so `serve` restarts on the new binary.

### Uninstalling

```zsh
whatsapp-mcp service uninstall
rm -f ~/.local/bin/whatsapp-mcp
# Optional: remove logs, config, and stored WhatsApp data
rm -rf ~/Library/Logs/whatsapp-mcp ~/.config/whatsapp-mcp ~/.local/share/whatsapp-mcp
```

Also unlink the device on your phone under **WhatsApp > Linked devices**.

## 9. Troubleshooting

- **macOS Gatekeeper blocks the binary:** Run
  `xattr -d com.apple.quarantine ~/.local/bin/whatsapp-mcp` after verifying its
  SHA-256 checksum.
- **Config file permission error:** Run
  `chmod 600 ~/.config/whatsapp-mcp/config.yaml`.
- **Port 8080 already in use:** Stop any foreground `whatsapp-mcp bridge`
  process, or set `bridge_address: 127.0.0.1:9090` (or `9090`) in `config.yaml`
  and re-run `whatsapp-mcp service install`.
- **Service exits immediately / `Not linked yet`:** Run `whatsapp-mcp link` in
  Terminal first, then run `whatsapp-mcp service install`.
- **Claude Desktop cannot find `whatsapp-mcp`:** Confirm `"command"` is an
  absolute path (not `~/...` or bare `whatsapp-mcp`) and check
  `~/Library/Logs/Claude/mcp-server-whatsapp.log`.
- **`messages.db` not found in MCP client:** Verify `bridge` and `serve` use
  the same `store_dir` in `config.yaml`. Both log their resolved `Store:` path
  on startup.
- **`Device logged out`:** The device was unlinked on your phone. Run
  `whatsapp-mcp service uninstall`, then `whatsapp-mcp link`, then
  `whatsapp-mcp service install`.
- **Smoke-test `serve` startup logs:** Run `whatsapp-mcp serve` briefly in
  Terminal (press `Ctrl+C` to exit) to check the startup block on `stderr`.
