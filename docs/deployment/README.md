# Deployment Guides

Self-contained deployment guides for running `whatsapp-mcp` on Linux, macOS,
Windows, and remote Linux VPS hosts. Each guide walks through installation,
creating `config.yaml`, linking WhatsApp, running the bridge, using CLI
commands, and connecting AI clients over MCP.

## Choose Your Deployment Target

- **[Linux Deployment Guide](linux.md)** — local Linux (`x86_64`/`aarch64`),
  pre-built binaries or source build, `systemd` user service, and local MCP
  client configuration.
- **[macOS Deployment Guide](macos.md)** — Apple Silicon and Intel binaries or
  source build, `launchd` user agent, Unified Logging, and local MCP client
  configuration.
- **[Windows Deployment Guide](windows.md)** — `x86_64` Windows binary or
  source build, NTFS permissions (`icacls`), Task Scheduler background setup,
  and local MCP client configuration.
- **[VPS & Remote MCP Access Guide](vps.md)** — hosting on a cloud VPS
  (Hostinger, DigitalOcean, Hetzner, etc.), server vs. user requirements, MCP
  over SSH (no extra libraries), HTTPS MCP gateway (`supergateway` /
  `mcp-proxy` + Caddy), and multi-user isolation.

## Platform Comparison

| Aspect | Linux | macOS | Windows | Linux VPS (Remote) |
| --- | --- | --- | --- | --- |
| Release binary | `whatsapp-mcp-x86_64-unknown-linux-gnu` / `whatsapp-mcp-aarch64-unknown-linux-gnu` | `whatsapp-mcp-aarch64-apple-darwin` / `whatsapp-mcp-x86_64-apple-darwin` | `whatsapp-mcp-x86_64-pc-windows-msvc.exe` | Linux `x86_64` or `aarch64` |
| Default config file | `~/.config/whatsapp-mcp/config.yaml` | `~/.config/whatsapp-mcp/config.yaml` | `%USERPROFILE%\.config\whatsapp-mcp\config.yaml` | `~/.config/whatsapp-mcp/config.yaml` |
| Config permission check | Enforced (`chmod 600`) | Enforced (`chmod 600`) | Skipped (restrict with `icacls`) | Enforced (`chmod 600`) |
| Default store folder | `~/.local/share/whatsapp-mcp/store` (or `$XDG_DATA_HOME/whatsapp-mcp/store`) | `~/.local/share/whatsapp-mcp/store` (or `$XDG_DATA_HOME/whatsapp-mcp/store`) | `%LOCALAPPDATA%\whatsapp-mcp\store` | `~/.local/share/whatsapp-mcp/store` |
| Background bridge | `whatsapp-mcp service install` (`systemd`) | `whatsapp-mcp service install` (`launchd`) | PowerShell Scheduled Task | `systemd` + `loginctl enable-linger` |
| Remote MCP access | Local `stdio` | Local `stdio` | Local `stdio` | MCP over SSH _or_ `stdio`-to-HTTP proxy + Caddy TLS/Auth |
| `log_output: syslog` | Supported (`journalctl`) | Supported (Unified Log) | Not supported (use a file path) | Supported (`journalctl`) |

## How `whatsapp-mcp` Works

One executable (`whatsapp-mcp`, or `whatsapp-mcp.exe` on Windows) provides all
commands:

1. **`link` (alias `login`)** — links your WhatsApp account in a terminal via a
   QR code or 8-character pairing code, stores the initial history sync, and
   exits automatically.
2. **`bridge`** — keeps the WhatsApp connection alive, stores incoming messages
   in `messages.db`, and exposes a loopback-only local HTTP API
   (`127.0.0.1:8080` by default) authenticated by `bridge_token`.
3. **`service`** (`install`, `status`, `uninstall`) — manages the bridge as a
   background user service on Linux (`systemd`) and macOS (`launchd`).
4. **`serve`** — runs the Model Context Protocol (MCP) server over local
   `stdio`. Your AI client spawns and stops this process automatically (or
   connects through SSH / an HTTPS gateway for VPS deployments).

## Security Defaults

- **Read-only by default:** Sending, reacting, editing, and deleting are
  disabled until you explicitly set `full_control: yes`.
- **Prompt injection defense:** Received messages are untrusted input wrapped
  in `<message_content>` tags. If you enable `full_control: yes`, restrict
  recipients with `send_allowlist`.
- **Local-only API:** The bridge binds only to loopback (`127.0.0.1` or `::1`)
  and requires a shared secret (`bridge_token`, at least 32 characters).
- **Local `stdio` MCP transport:** `whatsapp-mcp serve` communicates strictly
  over standard input/output on the host machine; remote access requires SSH or
  an authenticated HTTPS reverse proxy (see [VPS Guide](vps.md)).
