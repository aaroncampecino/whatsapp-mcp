# Windows Deployment Guide

Complete, self-contained guide for deploying `whatsapp-mcp` on Windows
(`x86_64`), from installing `whatsapp-mcp.exe` and creating `config.yaml` to
running the bridge as a Task Scheduler background job and connecting AI clients
over MCP.

## 1. Prerequisites

- **Windows 10 or Windows 11 (`x86_64`)** with PowerShell and Windows Terminal
  (recommended for clean QR code rendering).
- **A WhatsApp account** on your phone (Android or iOS).
- **FFmpeg (_optional_):** Needed only if you want `send_audio_message` to
  convert non-Opus audio (such as `.mp3` or `.wav`) into WhatsApp voice notes:

  ```powershell
  winget install Gyan.FFmpeg
  ```

- **Build toolchain (_only if building from source_):**
  [Rust (`rustup`)](https://rustup.rs) and the Visual Studio C++ Build Tools
  ("Desktop development with C++") for the bundled SQLite build.

## 2. Install `whatsapp-mcp.exe`

One executable (`whatsapp-mcp.exe`) runs the linker, the bridge, and the MCP
server.

### Option A: Download the Pre-Built Release Binary (Recommended)

Download `whatsapp-mcp-x86_64-pc-windows-msvc.exe` and `SHA256SUMS` from the
[GitHub Releases](https://github.com/erwinvaneijk/whatsapp-mcp/releases) page,
verify the SHA-256 hash, and place the binary in `%USERPROFILE%\bin`:

```powershell
$Version = "v1.5.0"  # Replace with the latest release tag
$Asset   = "whatsapp-mcp-x86_64-pc-windows-msvc.exe"
$BinDir  = "$env:USERPROFILE\bin"

New-Item -ItemType Directory -Force -Path $BinDir | Out-Null
Invoke-WebRequest -Uri "https://github.com/erwinvaneijk/whatsapp-mcp/releases/download/$Version/$Asset" -OutFile "$env:TEMP\$Asset"
Invoke-WebRequest -Uri "https://github.com/erwinvaneijk/whatsapp-mcp/releases/download/$Version/SHA256SUMS" -OutFile "$env:TEMP\SHA256SUMS"

# Verify SHA-256 checksum
$Actual   = (Get-FileHash "$env:TEMP\$Asset" -Algorithm SHA256).Hash.ToLower()
$Expected = (Select-String -Path "$env:TEMP\SHA256SUMS" -Pattern $Asset).Line.Split()[0].ToLower()
if ($Actual -ne $Expected) { throw "Checksum mismatch: expected $Expected, got $Actual" }

Move-Item -Force "$env:TEMP\$Asset" "$BinDir\whatsapp-mcp.exe"
```

Add `%USERPROFILE%\bin` to your user `PATH` (then open a new PowerShell
window):

```powershell
$UserPath = [Environment]::GetEnvironmentVariable("Path", "User")
if ($UserPath -notlike "*$env:USERPROFILE\bin*") {
    [Environment]::SetEnvironmentVariable("Path", "$UserPath;$env:USERPROFILE\bin", "User")
}
```

Verify the installation in a new PowerShell window:

```powershell
whatsapp-mcp.exe --version
```

### Option B: Build from Source

```powershell
git clone https://github.com/erwinvaneijk/whatsapp-mcp.git
cd whatsapp-mcp
cargo build --release
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\bin" | Out-Null
Copy-Item target\release\whatsapp-mcp.exe "$env:USERPROFILE\bin\whatsapp-mcp.exe"
whatsapp-mcp.exe --version
```

## 3. Create and Secure `config.yaml`

Both `whatsapp-mcp.exe bridge` and `whatsapp-mcp.exe serve` read settings from
`%USERPROFILE%\.config\whatsapp-mcp\config.yaml` (or the path in
`WHATSAPP_MCP_CONFIG`). Environment variables override values in the file,
**except** when running inside a Scheduled Task that does not inherit your
interactive shell variables—put all required settings in `config.yaml`.

### Generate a Bridge Token

The bridge requires a shared secret (`bridge_token`) of at least 32 characters
to authenticate requests from `whatsapp-mcp.exe serve`. Generate one in
PowerShell:

```powershell
$bytes = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
[Convert]::ToBase64String($bytes)
```

Copy the output for the next step.

### Create Folders and Write `config.yaml`

```powershell
New-Item -ItemType Directory -Force -Path `
    "$env:USERPROFILE\.config\whatsapp-mcp", `
    "$env:LOCALAPPDATA\whatsapp-mcp\store", `
    "$env:USERPROFILE\whatsapp-outbox" | Out-Null
```

Create `%USERPROFILE%\.config\whatsapp-mcp\config.yaml` with the content below.
Use **single quotes** (`'C:\...'`) or forward slashes (`C:/...`) for Windows
paths in YAML so backslashes are not treated as escape sequences:

```yaml
# Required: shared secret (at least 32 characters).
bridge_token: 'PASTE_YOUR_GENERATED_TOKEN_HERE'

# Loopback address for the bridge HTTP API (default: 127.0.0.1:8080).
# Accepts IP:PORT, [::1]:PORT, localhost:PORT, or a port number alone (e.g. 9090).
bridge_address:

# Folder holding messages.db, session.db, and downloaded media.
# Leave empty to use the Windows default: %LOCALAPPDATA%\whatsapp-mcp\store
# (Note: config.example.yaml sets ~/.local/share/whatsapp-mcp/store; leave empty
# or enter an explicit Windows path here.)
store_dir:

# Only folder send_file and send_audio_message may read from.
# Leave empty to disable sending files.
media_dir: 'C:\Users\YOUR_USER\whatsapp-outbox'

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

# Where logs go: stderr, stdout (bridge only; serve refuses stdout), or an
# absolute / ~/ file path. syslog is NOT available on Windows.
# Use a file path when running the bridge as a Scheduled Task (no terminal).
log_output: 'C:\Users\YOUR_USER\AppData\Local\whatsapp-mcp\bridge.log'

# text (default) or json (one JSON object per line).
log_format: text

# error, warn, info (default), or debug.
log_level: info
```

> **Note:** Unknown keys in `config.yaml` stop startup with the line number so
> typos cannot fail silently.

### Restrict NTFS Permissions

On Windows, POSIX `chmod 600`/`0700` checks do not apply, so `config.yaml` and
the store folder inherit parent ACLs. Keeping them inside `%USERPROFILE%`
already limits access to your user and Administrators; to lock them down
explicitly to your user account:

```powershell
icacls "$env:USERPROFILE\.config\whatsapp-mcp\config.yaml" /inheritance:r /grant:r "$($env:USERNAME):(F)"
icacls "$env:LOCALAPPDATA\whatsapp-mcp\store" /inheritance:r /grant:r "$($env:USERNAME):(OI)(CI)F"
```

### Complete Settings Reference

| `config.yaml` key | Environment variable | Used by | Default / Notes |
| --- | --- | --- | --- |
| `bridge_token` | `WHATSAPP_BRIDGE_TOKEN` | both | **Required.** Min 32 characters. |
| `bridge_address` | `WHATSAPP_BRIDGE_ADDRESS` | both | `127.0.0.1:8080`. Loopback only. |
| `store_dir` | `WHATSAPP_STORE_DIR` | both | `%LOCALAPPDATA%\whatsapp-mcp\store`. Overridden by `--store`. |
| `media_dir` | `WHATSAPP_MEDIA_DIR` | both | Unset (file sending disabled). |
| `full_control` | `WHATSAPP_FULL_CONTROL` | both | `no` (read-only). Accepts `1`, `true`, `yes`, `on`. Replaces deprecated `read_only` (`WHATSAPP_MCP_READ_ONLY`). |
| `send_allowlist` | `WHATSAPP_SEND_ALLOWLIST` | bridge | Empty (unrestricted when `full_control: yes`). Comma/semicolon/newline-separated in env. |
| `log_content` | `WHATSAPP_LOG_CONTENT` | bridge | `no`. Keeps message bodies out of logs. |
| `alert_to_self` | `WHATSAPP_ALERT_TO_SELF` | bridge | `no`. Sends `security:` alerts to your own WhatsApp number. |
| `pair_phone` | `WHATSAPP_PAIR_PHONE` | bridge | Unset (QR code linking). Country code digits, no leading `0`. |
| `device_name` | `WHATSAPP_DEVICE_NAME` | bridge | `Rust`. Applied on initial link only. |
| `log_output` | `WHATSAPP_LOG_OUTPUT` | both | `stderr`. Options on Windows: `stderr`, `stdout` (bridge only), or absolute/`~/` file path (`syslog` is unsupported). |
| `log_format` | `WHATSAPP_LOG_FORMAT` | both | `text`. Options: `text`, `json`. |
| `log_level` | `WHATSAPP_LOG_LEVEL` | both | `info`. Options: `error`, `warn`, `info`, `debug`. `RUST_LOG` overrides per module. |

To use a custom configuration file path instead of
`%USERPROFILE%\.config\whatsapp-mcp\config.yaml`, set the `WHATSAPP_MCP_CONFIG`
environment variable. When `WHATSAPP_MCP_CONFIG` is set, that file **must**
exist.

## 4. Link Your WhatsApp Account

Linking must be done interactively in a terminal (Windows Terminal or
PowerShell) before starting the background task:

```powershell
whatsapp-mcp.exe link
```

(`whatsapp-mcp.exe login` is an alias for `whatsapp-mcp.exe link`.)

### Linking with a QR Code (Default)

1. A QR code is printed to the console (`stderr`). If the block characters look
   garbled in legacy `conhost.exe`, widen the window, use **Windows Terminal**,
   or use a pairing code below.
2. On your phone, open **WhatsApp > Linked devices > Link a device** and scan
   the QR code.
3. After connecting, WhatsApp sends your recent chat history in batches.
4. `whatsapp-mcp.exe link` stores the history into `messages.db` and
   `session.db` and **exits automatically** once no new history arrives for 60
   seconds.

### Linking with a Pairing Code

If you prefer a pairing code instead of scanning a QR code, pass your phone
number with country code and no leading `0`:

```powershell
$env:WHATSAPP_PAIR_PHONE = "31612345678"
whatsapp-mcp.exe link
Remove-Item Env:WHATSAPP_PAIR_PHONE
```

On your phone, open **WhatsApp > Linked devices > Link a device > Link with
phone number instead** and enter the 8-character code displayed.

## 5. Run the Bridge

The bridge must stay running to receive new messages into `messages.db` and to
handle media downloads, group info lookups, and sending for
`whatsapp-mcp.exe serve`.

> **Note:** `whatsapp-mcp service` (`install`, `status`, `uninstall`) is for
> Linux (`systemd`) and macOS (`launchd`) only and returns an error on Windows.
> Use a **Scheduled Task** below instead.

### Option A: Background Scheduled Task (Recommended)

Make sure `log_output` in `config.yaml` points to a file (a scheduled task has
no terminal window), then register a task that starts when you log in and
restarts on failure:

```powershell
$Exe   = "$env:USERPROFILE\bin\whatsapp-mcp.exe"
$Store = "$env:LOCALAPPDATA\whatsapp-mcp\store"

$Action   = New-ScheduledTaskAction -Execute $Exe -Argument "bridge --store `"$Store`""
$Trigger  = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
$Settings = New-ScheduledTaskSettingsSet `
    -RestartCount 999 `
    -RestartInterval (New-TimeSpan -Minutes 1) `
    -ExecutionTimeLimit (New-TimeSpan -Seconds 0) `
    -AllowStartIfOnBatteries `
    -DontStopIfGoingOnBatteries

Register-ScheduledTask `
    -TaskName "whatsapp-mcp bridge" `
    -Action $Action `
    -Trigger $Trigger `
    -Settings $Settings `
    -Force
```

Start and manage the Scheduled Task from PowerShell:

```powershell
# Start it right now (without logging out and back in)
Start-ScheduledTask -TaskName "whatsapp-mcp bridge"

# Check status
Get-ScheduledTask -TaskName "whatsapp-mcp bridge" | Select-Object TaskName, State

# Follow the bridge log file
Get-Content "$env:LOCALAPPDATA\whatsapp-mcp\bridge.log" -Wait -Tail 30

# Filter security alerts
Select-String -Path "$env:LOCALAPPDATA\whatsapp-mcp\bridge.log" -Pattern "security:"

# Stop the bridge (e.g. before upgrading or re-linking)
Stop-ScheduledTask -TaskName "whatsapp-mcp bridge"

# Remove the Scheduled Task
Unregister-ScheduledTask -TaskName "whatsapp-mcp bridge" -Confirm:$false
```

### Option B: Foreground Terminal

Run the bridge directly in a PowerShell window and keep it open:

```powershell
whatsapp-mcp.exe bridge
```

Stop it with `Ctrl+C`. Reading stored messages via `serve` still works while
the bridge is stopped, but new messages will not arrive and `download_media`,
`get_group_info`, and send tools require the bridge to be running.

## 6. CLI Command Reference

| Command | Alias | Flags | Purpose |
| --- | --- | --- | --- |
| `whatsapp-mcp.exe link` | `login` | `--store DIR` | Link WhatsApp via QR or pairing code, store initial history sync, then exit. Does not open the local HTTP API. |
| `whatsapp-mcp.exe bridge` | — | `--store DIR` | Run the WhatsApp bridge in the foreground and serve the local API on `bridge_address`. |
| `whatsapp-mcp.exe service ...` | — | — | Not supported on Windows; use Task Scheduler (`Register-ScheduledTask`). |
| `whatsapp-mcp.exe serve` | — | `--store DIR`, `--bridge-url URL` | Start the MCP server over `stdio`. Spawned by MCP clients; stdout carries MCP JSON-RPC and stderr carries logs. |
| `whatsapp-mcp.exe --version` | `-V` | — | Print the binary version. |
| `whatsapp-mcp.exe --help` | `-h` | — | Print CLI usage help (works on subcommands too, e.g. `whatsapp-mcp.exe serve --help`). |

Store folder resolution order: `--store DIR` > `WHATSAPP_STORE_DIR` >
`store_dir` in `config.yaml` > `%LOCALAPPDATA%\whatsapp-mcp\store`.

Bridge URL resolution order for `serve`: `--bridge-url URL` >
`WHATSAPP_BRIDGE_ADDRESS` > `bridge_address` in `config.yaml` >
`http://127.0.0.1:8080/api`.

## 7. Connect AI Clients via MCP

`whatsapp-mcp.exe serve` implements the **local `stdio` MCP transport**. Always
use the **absolute path** to `whatsapp-mcp.exe` in client configs, and remember
that JSON files require **escaped backslashes** (`\\`), for example
`C:\\Users\\YOUR_USER\\bin\\whatsapp-mcp.exe`.

> **Tip:** If you set `log_output` to a file in `config.yaml` for the Scheduled
> Task, you can optionally add `"WHATSAPP_LOG_OUTPUT": "stderr"` in the MCP
> client's `"env"` block so `serve` logs go to the client's own MCP log instead
> of mixing with `bridge.log`.

### Claude Desktop

1. Open (or create) `%APPDATA%\Claude\claude_desktop_config.json` (in
   PowerShell: `notepad "$env:APPDATA\Claude\claude_desktop_config.json"`):

   ```json
   {
     "mcpServers": {
       "whatsapp": {
         "command": "C:\\Users\\YOUR_USER\\bin\\whatsapp-mcp.exe",
         "args": ["serve"],
         "env": {
           "WHATSAPP_LOG_OUTPUT": "stderr"
         }
       }
     }
   }
   ```

2. Fully quit Claude Desktop (including from the system tray) and reopen it.
3. Check Claude Desktop's MCP log if needed:

   ```powershell
   Get-Content "$env:APPDATA\Claude\logs\mcp-server-whatsapp.log" -Wait -Tail 30
   ```

### Claude Code

#### Option A: Official Claude Code Plugin

On Windows, Claude Code runs the plugin launcher through Git Bash, downloads
and verifies `whatsapp-mcp-x86_64-pc-windows-msvc.exe`, and starts `serve`:

```powershell
claude plugin install whatsapp-mcp --marketplace erwinvaneijk/whatsapp-mcp
```

Then ask Claude to set up WhatsApp (runs the bundled `whatsapp-setup` skill).
If you already installed `whatsapp-mcp.exe` manually, use Option B below
instead.

#### Option B: Manual MCP Configuration

Register via the Claude Code CLI:

```powershell
claude mcp add whatsapp -- C:\Users\YOUR_USER\bin\whatsapp-mcp.exe serve
```

Or edit `%USERPROFILE%\.claude.json` (user scope) or `.mcp.json` (project
scope):

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "C:\\Users\\YOUR_USER\\bin\\whatsapp-mcp.exe",
      "args": ["serve"]
    }
  }
}
```

### ChatGPT and OpenAI Codex CLI

**Important limitation for ChatGPT web/desktop connectors:** `whatsapp-mcp.exe
serve` speaks **local `stdio` MCP only** and does not expose an HTTP/SSE
endpoint. ChatGPT's cloud MCP connectors require a remote HTTPS MCP server, so
ChatGPT cannot connect directly to `whatsapp-mcp`.

Two ways to use OpenAI models with `whatsapp-mcp`:

1. **OpenAI Codex CLI (Recommended for OpenAI users):** Codex CLI supports
   local `stdio` MCP servers natively. Register `whatsapp-mcp` via the CLI:

   ```powershell
   codex mcp add whatsapp -- C:\Users\YOUR_USER\bin\whatsapp-mcp.exe serve
   ```

   Or add it to `%USERPROFILE%\.codex\config.toml` (single quotes in TOML keep
   Windows backslashes literal):

   ```toml
   [mcp_servers.whatsapp]
   command = 'C:\Users\YOUR_USER\bin\whatsapp-mcp.exe'
   args = ["serve"]
   ```

2. **Third-party `stdio`-to-HTTP bridge (_advanced / use with caution_):** If
   you specifically need ChatGPT web connectors, you would have to wrap
   `whatsapp-mcp.exe serve` behind a third-party `stdio`-to-HTTP MCP proxy
   (such as `mcp-proxy` or `supergateway`) and expose it over an authenticated
   HTTPS tunnel. **Security warning:** exposing your personal WhatsApp archive
   over the internet significantly increases risk—keep `full_control: no`,
   require strong authentication on the proxy, and restrict network access.

### Cursor

Add to `%USERPROFILE%\.cursor\mcp.json` (global) or `.cursor\mcp.json`
(workspace), then restart Cursor:

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "C:\\Users\\YOUR_USER\\bin\\whatsapp-mcp.exe",
      "args": ["serve"]
    }
  }
}
```

### VS Code (GitHub Copilot MCP)

VS Code uses `"servers"` with `"type": "stdio"`. Add to `.vscode\mcp.json`
(workspace) or your user `mcp.json`:

```json
{
  "servers": {
    "whatsapp": {
      "type": "stdio",
      "command": "C:\\Users\\YOUR_USER\\bin\\whatsapp-mcp.exe",
      "args": ["serve"]
    }
  }
}
```

### Windsurf, Roo Code, Cline, and Other `stdio` MCP Clients

Most local MCP clients use the standard `mcpServers` format. To point `serve`
at a custom config file or override `log_output`, add an `"env"` block:

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "C:\\Users\\YOUR_USER\\bin\\whatsapp-mcp.exe",
      "args": ["serve"],
      "env": {
        "WHATSAPP_MCP_CONFIG": "C:\\Users\\YOUR_USER\\.config\\whatsapp-mcp\\config.yaml",
        "WHATSAPP_LOG_OUTPUT": "stderr"
      }
    }
  }
}
```

> **Enabling sending:** Both `bridge` and `serve` enforce `full_control`. Set
> `full_control: yes` (and ideally `send_allowlist`) in `config.yaml`, restart
> the Scheduled Task (`Stop-ScheduledTask` then `Start-ScheduledTask`), and
> restart your MCP client.

## 8. Upgrading and Uninstalling

### Upgrading

1. Stop the running bridge (Windows locks executables that are running):

   ```powershell
   Stop-ScheduledTask -TaskName "whatsapp-mcp bridge"
   ```

2. Replace `%USERPROFILE%\bin\whatsapp-mcp.exe` with the newly downloaded (or
   rebuilt) binary.
3. Start the Scheduled Task again:

   ```powershell
   Start-ScheduledTask -TaskName "whatsapp-mcp bridge"
   ```

4. Restart your MCP client so `serve` launches the new binary.

### Uninstalling

```powershell
Stop-ScheduledTask -TaskName "whatsapp-mcp bridge" -ErrorAction SilentlyContinue
Unregister-ScheduledTask -TaskName "whatsapp-mcp bridge" -Confirm:$false -ErrorAction SilentlyContinue
Remove-Item -Force "$env:USERPROFILE\bin\whatsapp-mcp.exe" -ErrorAction SilentlyContinue

# Optional: remove config and stored WhatsApp data
Remove-Item -Recurse -Force "$env:USERPROFILE\.config\whatsapp-mcp" -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\whatsapp-mcp" -ErrorAction SilentlyContinue
```

Also unlink the device on your phone under **WhatsApp > Linked devices**.

## 9. Troubleshooting

- **`log_output: syslog` fails on Windows:** `syslog` is unavailable on
  Windows. Set `log_output` to `stderr` or an explicit file path such as
  `'C:\Users\YOUR_USER\AppData\Local\whatsapp-mcp\bridge.log'`.
- **YAML parse error on Windows paths:** Wrap paths containing backslashes in
  **single quotes** (`'C:\Users\...'`) or use forward slashes (`C:/Users/...`).
- **JSON parse error in MCP client config:** Double every backslash in JSON
  (`"C:\\Users\\YOUR_USER\\bin\\whatsapp-mcp.exe"`).
- **Garbled QR code during `link`:** Run `whatsapp-mcp.exe link` in **Windows
  Terminal** with a larger window, or link with `WHATSAPP_PAIR_PHONE`.
- **Port 8080 already in use:** Stop any foreground `whatsapp-mcp.exe bridge`
  process, or set `bridge_address: 127.0.0.1:9090` (or `9090`) in `config.yaml`
  and restart the Scheduled Task.
- **Bridge and MCP client see different stores:** Remember `config.example.yaml`
  sets `store_dir: ~/.local/share/whatsapp-mcp/store`, whereas the Windows
  default when unset is `%LOCALAPPDATA%\whatsapp-mcp\store`. Ensure the
  Scheduled Task's `--store` argument matches `store_dir` (or omit `--store`
  from the Scheduled Task so both commands resolve `store_dir` identically).
- **`Device logged out`:** Stop the Scheduled Task, run `whatsapp-mcp.exe link`
  in PowerShell, then start the Scheduled Task again.
- **Smoke-test `serve` startup logs:** Run
  `$env:WHATSAPP_LOG_OUTPUT="stderr"; whatsapp-mcp.exe serve` briefly in
  PowerShell (press `Ctrl+C` to exit) to check the startup block (`Store:`,
  `Bridge:`, `full_control`, and config file path).
