# Linux Deployment Guide

Complete, self-contained guide for deploying `whatsapp-mcp` on Linux (`x86_64`
or `aarch64`), from installing the binary and writing `config.yaml` to running
the `systemd` background service and connecting AI clients over MCP.

> **Deploying on a remote VPS (Hostinger, DigitalOcean, Hetzner, etc.)?** See
> the dedicated [VPS & Remote MCP Access Guide](vps.md) for server vs. user
> requirements, MCP over SSH, and HTTPS MCP gateway setup.

## 1. Prerequisites

- **Linux (`x86_64` or `aarch64`)** with `systemd` (for `whatsapp-mcp service`)
  or a terminal multiplexer such as `tmux` if you prefer running the bridge
  manually.
- **A WhatsApp account** on your phone (Android or iOS).
- **FFmpeg (_optional_):** Needed only if you want `send_audio_message` to
  convert non-Opus audio (such as `.mp3` or `.wav`) into WhatsApp voice notes.
  Install with your package manager, for example:

  ```bash
  sudo apt install ffmpeg   # Debian / Ubuntu
  sudo dnf install ffmpeg   # Fedora
  ```

- **Build toolchain (_only if building from source_):**
  [Rust (`rustup`)](https://rustup.rs) and a C compiler (`gcc` or `clang`) for
  the bundled SQLite build.

## 2. Install `whatsapp-mcp`

One binary (`whatsapp-mcp`) runs the linker, the bridge, the service manager,
and the MCP server.

### Option A: Download a Pre-Built Release Binary (Recommended)

Check your CPU architecture first:

```bash
uname -m
```

- `x86_64` uses `whatsapp-mcp-x86_64-unknown-linux-gnu`
- `aarch64` uses `whatsapp-mcp-aarch64-unknown-linux-gnu`

Download the matching binary and `SHA256SUMS` from the
[GitHub Releases](https://github.com/erwinvaneijk/whatsapp-mcp/releases) page,
verify the checksum, and install it to `~/.local/bin`:

```bash
mkdir -p ~/.local/bin
cd /tmp

# Replace <VERSION> (e.g. v1.5.0) and <ARCH> (x86_64 or aarch64)
VERSION="v1.5.0"
ARCH="$(uname -m)"
ASSET="whatsapp-mcp-${ARCH}-unknown-linux-gnu"

curl -fLO "https://github.com/erwinvaneijk/whatsapp-mcp/releases/download/${VERSION}/${ASSET}"
curl -fLO "https://github.com/erwinvaneijk/whatsapp-mcp/releases/download/${VERSION}/SHA256SUMS"

sha256sum -c SHA256SUMS --ignore-missing
install -m 755 "${ASSET}" ~/.local/bin/whatsapp-mcp
```

Ensure `~/.local/bin` is on your `PATH` (add
`export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc` or `~/.zshrc` if needed),
then verify:

```bash
whatsapp-mcp --version
```

### Option B: Build from Source

```bash
git clone https://github.com/erwinvaneijk/whatsapp-mcp.git
cd whatsapp-mcp
cargo build --release
install -m 755 target/release/whatsapp-mcp ~/.local/bin/whatsapp-mcp
whatsapp-mcp --version
```

## 3. Create and Secure `config.yaml`

Both `whatsapp-mcp bridge` and `whatsapp-mcp serve` read settings from
`~/.config/whatsapp-mcp/config.yaml` (or the path in `WHATSAPP_MCP_CONFIG`).
Environment variables override values in the file, **except** when running via
`whatsapp-mcp service`: the `systemd` unit reads only `config.yaml` (and
`WHATSAPP_MCP_CONFIG` if set at install time).

### Generate a Bridge Token

The bridge requires a shared secret (`bridge_token`) of at least 32 characters
to authenticate requests from `whatsapp-mcp serve`:

```bash
head -c 32 /dev/urandom | base64
```

Copy the output for the next step.

### Write `~/.config/whatsapp-mcp/config.yaml`

Create the directory and lock down permissions. On Linux, `bridge` and `serve`
**refuse to start** if group or other users can read or modify `config.yaml`
(`chmod 600` is mandatory).

```bash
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
# $XDG_DATA_HOME/whatsapp-mcp/store or ~/.local/share/whatsapp-mcp/store.
store_dir: ~/.local/share/whatsapp-mcp/store

# Only folder send_file and send_audio_message may read from.
# Leave empty to disable sending files.
media_dir: /home/YOUR_USER/whatsapp-outbox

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

# Where logs go: stderr (default), stdout (bridge only; serve refuses stdout),
# syslog (writes to journal/syslog), or an absolute / ~/ file path.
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
| `log_output` | `WHATSAPP_LOG_OUTPUT` | both | `stderr`. Options: `stderr`, `stdout` (bridge only), `syslog`, or absolute/`~/` file path. |
| `log_format` | `WHATSAPP_LOG_FORMAT` | both | `text`. Options: `text`, `json`. |
| `log_level` | `WHATSAPP_LOG_LEVEL` | both | `info`. Options: `error`, `warn`, `info`, `debug`. `RUST_LOG` overrides per module. |

To use a custom configuration file path instead of
`~/.config/whatsapp-mcp/config.yaml`, set `WHATSAPP_MCP_CONFIG`:

```bash
export WHATSAPP_MCP_CONFIG="/etc/whatsapp-mcp/config.yaml"
```

When `WHATSAPP_MCP_CONFIG` is set, that file **must** exist.

## 4. Link Your WhatsApp Account

Linking must be done interactively in a terminal before installing the
background service:

```bash
whatsapp-mcp link
```

(`whatsapp-mcp login` is an alias for `whatsapp-mcp link`.)

### Linking with a QR Code (Default)

1. A QR code is printed to the terminal (`stderr`).
2. On your phone, open **WhatsApp > Linked devices > Link a device** and scan
   the QR code.
3. After connecting, WhatsApp sends your recent chat history in batches.
4. `whatsapp-mcp link` stores the history into `messages.db` and `session.db`
   and **exits automatically** once no new history arrives for 60 seconds.

### Linking with a Pairing Code (Headless / SSH Terminals)

If your terminal renders the QR code poorly or you are over SSH:

1. Set `pair_phone` in `config.yaml` (or pass `WHATSAPP_PAIR_PHONE` once) using
   digits with country code and no leading `0`:

   ```bash
   WHATSAPP_PAIR_PHONE="31612345678" whatsapp-mcp link
   ```

2. On your phone, open **WhatsApp > Linked devices > Link a device > Link with
   phone number instead** and enter the 8-character code shown in the terminal.

The bridge enforces `0700` on the store folder and `0600` on `session.db`,
`messages.db`, and downloaded media.

## 5. Run the Bridge

The bridge must stay running to receive new messages into `messages.db` and to
handle media downloads, group lookups, and sending for `whatsapp-mcp serve`.

### Option A: Background `systemd` User Service (Recommended)

Install and start the user unit
(`~/.config/systemd/user/whatsapp-mcp-bridge.service`):

```bash
whatsapp-mcp service install
whatsapp-mcp service status
```

What `service install` does:

- Verifies the store is already linked (`session.db` exists).
- Verifies `bridge_token` is set in `config.yaml` (not just in your shell).
- Checks that `bridge_address` (default `127.0.0.1:8080`) is free.
- Writes the unit file with absolute paths for the binary and store (plus
  `WHATSAPP_MCP_CONFIG` if it was set in your environment at install time).
- Enables and starts `whatsapp-mcp-bridge.service` with `Restart=on-failure`
  (`RestartSec=10`).

#### Keep Running After Logout / On a Headless Server

By default, `systemd --user` services stop when you log out. Enable lingering
for your user so the bridge starts at boot and runs unattended:

```bash
loginctl enable-linger "$USER"
```

For connecting remote MCP clients to a headless Linux VPS, see
[VPS & Remote MCP Access Guide](vps.md).

#### Inspect Logs and Manage the Service

```bash
# Service status
whatsapp-mcp service status

# Follow live logs (when log_output is stderr or syslog)
journalctl --user -u whatsapp-mcp-bridge -f

# Filter security alerts (prompt injection tags or refused sends)
journalctl --user -u whatsapp-mcp-bridge -f | grep security:

# Restart after changing config.yaml or upgrading the binary
systemctl --user restart whatsapp-mcp-bridge

# Or re-run install (required if you moved the binary or store folder)
whatsapp-mcp service install

# Stop and remove the service unit
whatsapp-mcp service uninstall
```

### Option B: Foreground Terminal

Run the bridge directly in a terminal or `tmux` session:

```bash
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
| `whatsapp-mcp service install` | — | `--store DIR` | Install, enable, and start `~/.config/systemd/user/whatsapp-mcp-bridge.service`. Requires a linked store and `bridge_token` in `config.yaml`. |
| `whatsapp-mcp service status` | — | — | Show whether the `systemd` user unit is installed, active, and enabled. |
| `whatsapp-mcp service uninstall` | — | — | Stop, disable, and delete the `systemd` user unit. |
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
`/home/YOUR_USER/.local/bin/whatsapp-mcp`), because MCP clients launch servers
from an arbitrary working directory and may not load your shell's `PATH`.

Verify your exact binary path first:

```bash
realpath "$(command -v whatsapp-mcp)"
```

### Claude Code

#### Option A: Official Claude Code Plugin

The plugin downloads and verifies the release binary automatically and connects
`whatsapp-mcp serve`:

```bash
claude plugin install whatsapp-mcp --marketplace erwinvaneijk/whatsapp-mcp
```

Then ask Claude to set up WhatsApp (uses the bundled `whatsapp-setup` skill).
If you already installed the binary and bridge service manually, you can use
Option B below instead.

#### Option B: Manual MCP Configuration

Add the server with the Claude Code CLI:

```bash
claude mcp add whatsapp -- /home/YOUR_USER/.local/bin/whatsapp-mcp serve
```

Or add it directly to `~/.claude.json` (user scope) or `.mcp.json` (project
scope):

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "/home/YOUR_USER/.local/bin/whatsapp-mcp",
      "args": ["serve"]
    }
  }
}
```

### Claude Desktop (Linux)

Anthropic does not publish an official native Linux build of Claude Desktop. If
you run a community Linux package or wrapper, add the same JSON block to
`~/.config/Claude/claude_desktop_config.json` and restart the app:

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "/home/YOUR_USER/.local/bin/whatsapp-mcp",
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

   ```bash
   codex mcp add whatsapp -- /home/YOUR_USER/.local/bin/whatsapp-mcp serve
   ```

   Or add it to `~/.codex/config.toml`:

   ```toml
   [mcp_servers.whatsapp]
   command = "/home/YOUR_USER/.local/bin/whatsapp-mcp"
   args = ["serve"]
   ```

2. **Third-party `stdio`-to-HTTP bridge (_advanced / use with caution_):** If
   you specifically need ChatGPT web connectors, wrap `whatsapp-mcp serve`
   behind a `stdio`-to-HTTP proxy and an authenticated HTTPS reverse proxy. See
   Method B in the [VPS & Remote MCP Access Guide](vps.md).

### Cursor

Add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (workspace), then
restart Cursor:

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "/home/YOUR_USER/.local/bin/whatsapp-mcp",
      "args": ["serve"]
    }
  }
}
```

### VS Code (GitHub Copilot MCP)

VS Code uses the `"servers"` top-level key with `"type": "stdio"`. Add to
`.vscode/mcp.json` (workspace) or your user `mcp.json`:

```json
{
  "servers": {
    "whatsapp": {
      "type": "stdio",
      "command": "/home/YOUR_USER/.local/bin/whatsapp-mcp",
      "args": ["serve"]
    }
  }
}
```

### Windsurf, Roo Code, Cline, and Other `stdio` MCP Clients

Most local MCP clients accept the standard `mcpServers` format (`command` +
`args`). If you keep `config.yaml` in a non-default location or want per-client
overrides, add an `"env"` block:

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "/home/YOUR_USER/.local/bin/whatsapp-mcp",
      "args": ["serve"],
      "env": {
        "WHATSAPP_MCP_CONFIG": "/home/YOUR_USER/.config/whatsapp-mcp/config.yaml"
      }
    }
  }
}
```

> **Enabling sending:** Both `bridge` and `serve` enforce `full_control`. To
> allow sending, set `full_control: yes` (and ideally `send_allowlist`) in
> `~/.config/whatsapp-mcp/config.yaml`, restart the bridge service
> (`systemctl --user restart whatsapp-mcp-bridge`), and restart your MCP client.

## 8. Upgrading and Uninstalling

### Upgrading

1. Download (or rebuild) the new `whatsapp-mcp` binary and replace
   `~/.local/bin/whatsapp-mcp`.
2. Restart the bridge so it picks up the new binary:

   ```bash
   whatsapp-mcp service install
   whatsapp-mcp service status
   ```

3. Restart your MCP client (or reconnect MCP servers) so `serve` restarts on
   the new binary.

### Uninstalling

```bash
whatsapp-mcp service uninstall
rm -f ~/.local/bin/whatsapp-mcp
# Optional: remove config and stored WhatsApp data
rm -rf ~/.config/whatsapp-mcp ~/.local/share/whatsapp-mcp
```

Also unlink the device on your phone under **WhatsApp > Linked devices**.

## 9. Troubleshooting

- **Config file permission error:** Run
  `chmod 600 ~/.config/whatsapp-mcp/config.yaml`.
- **Port 8080 already in use:** Stop any foreground `whatsapp-mcp bridge`
  process, or set `bridge_address: 127.0.0.1:9090` (or `9090`) in `config.yaml`
  and run `whatsapp-mcp service install` again. Both `bridge` and `serve` read
  `bridge_address`.
- **Service exits immediately / `Not linked yet`:** Run `whatsapp-mcp link` in
  a terminal first, then run `whatsapp-mcp service install`.
- **`messages.db` not found in MCP client:** Verify `bridge` and `serve` point
  to the same `store_dir` in `config.yaml`. Both log their resolved `Store:`
  path on startup.
- **`Device logged out`:** The device was unlinked from your phone. Stop the
  service (`whatsapp-mcp service uninstall`), run `whatsapp-mcp link`, then run
  `whatsapp-mcp service install`.
- **`systemctl --user` fails over SSH ("Failed to connect to bus"):** Ensure
  `XDG_RUNTIME_DIR="/run/user/$(id -u)"` is exported and lingering is enabled
  (`sudo loginctl enable-linger "$USER"`).
- **Smoke-test `serve` startup logs:** Run `whatsapp-mcp serve` briefly in a
  terminal (then press `Ctrl+C`) to inspect the startup block on `stderr`
  (config file loaded, `full_control`, `store_dir`, `messages.db` status, and
  `Bridge:` URL).
