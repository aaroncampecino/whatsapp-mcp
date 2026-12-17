# VPS Deployment & Remote MCP Access Guide

Complete guide for deploying `whatsapp-mcp` on a Linux VPS (such as Hostinger,
DigitalOcean, Hetzner, Linode, or AWS EC2) and letting yourself or other users
connect to it via MCP.

## 1. Architecture Overview

Two design rules in `whatsapp-mcp` shape how a VPS deployment works:

1. **`whatsapp-mcp bridge` binds to loopback only** (`127.0.0.1` or `::1`,
   port `8080` by default) and writes to `messages.db` on local disk.
2. **`whatsapp-mcp serve` speaks local `stdio` MCP only** (standard
   input/output). It reads `messages.db` directly and calls the bridge's
   loopback API, so **`bridge` and `serve` must run on the same VPS**.

To let users on laptops, desktops, or cloud AI apps connect over MCP, choose
one of two connection methods:

- **Method A — MCP over SSH (Recommended for you or a small trusted team):**
  The user's MCP client runs `ssh` as its local command and pipes `stdio` to
  `whatsapp-mcp serve` on the VPS. No extra libraries on the VPS or user
  machine, and no public HTTP ports.
- **Method B — Remote HTTPS MCP Gateway (For non-SSH users & web AI clients):**
  A `stdio`-to-HTTP MCP proxy (`supergateway` or `mcp-proxy`) runs on the VPS
  behind **Caddy** or **Nginx** with HTTPS (TLS) and Bearer token
  authentication. Works with remote HTTP MCP clients and cloud connectors
  (Claude.ai, ChatGPT custom connectors, Cursor, VS Code).

## 2. Requirements & Libraries (VPS vs. User)

`whatsapp-mcp` itself is a single compiled Rust binary with SQLite built in—it
requires **no Python, Node.js, or Go runtime** to run `link`, `bridge`,
`service`, or `serve`. Extra libraries are only needed if you use **Method B**
(HTTPS gateway) or optional audio conversion.

### Core VPS Requirements (Required for All Methods)

| Component | Required? | Purpose |
| --- | --- | --- |
| Linux VPS (`x86_64` or `aarch64`) with `systemd` | Yes | Runs `whatsapp-mcp` and `whatsapp-mcp-bridge.service`. |
| Non-root Linux user + `openssh-server` | Yes | Runs the bridge securely and provides SSH access. |
| `whatsapp-mcp` binary | Yes | Pre-built Linux release binary (standard `glibc`). |
| `ffmpeg` | Optional | Only if using `send_audio_message` with non-Opus audio (`.mp3`, `.wav`). |
| Rust + C compiler (`gcc`/`clang`) | Optional | Only if compiling from source instead of downloading the release binary. |

### Additional Requirements by Connection Method

| Method | Extra VPS Libraries / Services | User Machine Requirements |
| --- | --- | --- |
| **Method A: MCP over SSH** | **None.** Uses existing `openssh-server`. | OpenSSH client (`ssh` — pre-installed on Windows 10/11, macOS, Linux), an authorized SSH private key, and a local `stdio` MCP client (Claude Desktop, Claude Code, Cursor, VS Code, Codex CLI). **No local `whatsapp-mcp` binary or extra libraries needed.** |
| **Method B: HTTPS MCP Gateway** | 1. Domain name pointing to the VPS IP.<br>2. One `stdio`-to-HTTP proxy:<br>- **Node.js 18+** + `supergateway` (`npm`), _or_<br>- **Python 3.10+** + `mcp-proxy` (`uv`/`pipx`).<br>3. Reverse proxy for TLS & auth (**Caddy** or **Nginx + Certbot**). | - **Native HTTP MCP clients** (Claude Code, Cursor, VS Code, Claude.ai web, ChatGPT connectors): **nothing extra to install**—just the HTTPS URL and Bearer token.<br>- **Legacy `stdio`-only clients** (e.g. Claude Desktop `claude_desktop_config.json`): **Node.js 18+** to run `npx mcp-remote` as a local bridge to the HTTPS URL. |

## 3. Set Up `whatsapp-mcp` on the VPS

Run these steps on your VPS (Ubuntu/Debian commands shown; adjust package
commands for Fedora/Rocky/AlmaLinux).

### 3.1 Prepare a Non-Root User & Firewall

If your VPS (like a fresh Hostinger KVM instance) logs you in as `root`, create
a dedicated non-root user first:

```bash
# Run as root
adduser wa-mcp
usermod -aG sudo wa-mcp
mkdir -p /home/wa-mcp/.ssh
cp ~/.ssh/authorized_keys /home/wa-mcp/.ssh/
chown -R wa-mcp:wa-mcp /home/wa-mcp/.ssh
chmod 700 /home/wa-mcp/.ssh
chmod 600 /home/wa-mcp/.ssh/authorized_keys
```

Configure the firewall (`ufw`) to allow SSH (and HTTPS `443` only if using
Method B). **Never** expose port `8080` (bridge) or `8091` (MCP proxy):

```bash
sudo ufw allow OpenSSH
# Uncomment only if you use Method B (HTTPS MCP Gateway):
# sudo ufw allow 80/tcp
# sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

Switch to your non-root user via SSH (`ssh wa-mcp@YOUR_VPS_IP`) for all steps
below.

### 3.2 Install `whatsapp-mcp` (and Optional FFmpeg)

```bash
mkdir -p ~/.local/bin
cd /tmp

# Replace VERSION with the latest release tag from GitHub Releases
VERSION="v1.5.0"
ARCH="$(uname -m)"   # x86_64 or aarch64
ASSET="whatsapp-mcp-${ARCH}-unknown-linux-gnu"

curl -fLO "https://github.com/erwinvaneijk/whatsapp-mcp/releases/download/${VERSION}/${ASSET}"
curl -fLO "https://github.com/erwinvaneijk/whatsapp-mcp/releases/download/${VERSION}/SHA256SUMS"

sha256sum -c SHA256SUMS --ignore-missing
install -m 755 "${ASSET}" ~/.local/bin/whatsapp-mcp

# Add ~/.local/bin to PATH if not already present
grep -qxF 'export PATH="$HOME/.local/bin:$PATH"' ~/.bashrc || \
  echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
export PATH="$HOME/.local/bin:$PATH"

whatsapp-mcp --version
```

Optional, for converting `.mp3`/`.wav` to WhatsApp voice notes:

```bash
sudo apt update && sudo apt install -y ffmpeg
```

### 3.3 Create and Secure `config.yaml`

Generate a 32+ character shared secret:

```bash
head -c 32 /dev/urandom | base64
```

Create directories and lock permissions (`chmod 600` is strictly enforced):

```bash
mkdir -p ~/.config/whatsapp-mcp ~/.local/share/whatsapp-mcp/store ~/whatsapp-outbox
touch ~/.config/whatsapp-mcp/config.yaml
chmod 600 ~/.config/whatsapp-mcp/config.yaml
```

Write `~/.config/whatsapp-mcp/config.yaml`:

```yaml
bridge_token: "PASTE_YOUR_GENERATED_TOKEN_HERE"
bridge_address: 127.0.0.1:8080
store_dir: ~/.local/share/whatsapp-mcp/store
media_dir: /home/wa-mcp/whatsapp-outbox

# Keep read-only (no) unless remote users are explicitly trusted to send.
full_control: no

# If full_control is yes, restrict recipients here:
send_allowlist:
  # - 31612345678
  # - 120363000000000000@g.us

log_content: no
alert_to_self: yes
log_output: stderr
log_format: text
log_level: info
```

### 3.4 Link WhatsApp Over SSH

Over SSH, pairing with an 8-character code (`WHATSAPP_PAIR_PHONE`) avoids
terminal QR-code font issues. Pass your number with country code and no leading
`0`:

```bash
WHATSAPP_PAIR_PHONE="31612345678" whatsapp-mcp link
```

On your phone, open **WhatsApp > Linked devices > Link a device > Link with
phone number instead** and enter the code. (Or run `whatsapp-mcp link` without
`WHATSAPP_PAIR_PHONE` to scan a QR code.)

Wait for `whatsapp-mcp link` to finish syncing your recent history and exit on
its own (after 60 seconds with no new history chunks).

### 3.5 Install the Persistent `systemd` Bridge Service

```bash
whatsapp-mcp service install
whatsapp-mcp service status
```

Enable lingering so the user service starts on VPS reboot and stays alive after
you disconnect from SSH:

```bash
sudo loginctl enable-linger "$USER"
```

Verify the bridge is running and connected:

```bash
journalctl --user -u whatsapp-mcp-bridge -n 30 --no-pager
```

---

## 4. Method A: Connect Users via MCP over SSH

This is the simplest and most secure setup when you (or a small team) can
authenticate to the VPS with SSH keys. No proxy libraries or public HTTPS ports
are required.

### 4.1 One-Time Client Setup (User's Machine)

1. Generate an SSH key pair (if the user does not have one):

   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/whatsapp_vps_ed25519
   ```

2. Add the user's public key (`~/.ssh/whatsapp_vps_ed25519.pub`) to
   `/home/wa-mcp/.ssh/authorized_keys` on the VPS.
3. Optional hardening: restrict that key in `authorized_keys` so it can **only**
   execute `whatsapp-mcp serve` (no interactive shell or port forwarding):

   ```text
   command="/home/wa-mcp/.local/bin/whatsapp-mcp serve",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty ssh-ed25519 AAAA... user@laptop
   ```

4. Test from the user's machine to accept the VPS host key and verify startup
   (press `Ctrl+C` once the startup block prints to `stderr`):

   ```bash
   ssh -T -i ~/.ssh/whatsapp_vps_ed25519 wa-mcp@YOUR_VPS_IP /home/wa-mcp/.local/bin/whatsapp-mcp serve
   ```

### 4.2 User MCP Client Configs (Method A)

Use `-T` (disables pseudo-TTY so `stdout` stays valid JSON-RPC) and
`-o BatchMode=yes` (fails fast instead of hanging on a password prompt).

**Claude Desktop / Cursor / Claude Code / Windsurf / Roo Code (Linux & macOS):**

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "ssh",
      "args": [
        "-T",
        "-o", "BatchMode=yes",
        "-i", "/Users/YOUR_USER/.ssh/whatsapp_vps_ed25519",
        "wa-mcp@YOUR_VPS_IP",
        "/home/wa-mcp/.local/bin/whatsapp-mcp",
        "serve"
      ]
    }
  }
}
```

**Windows users** (uses Windows' built-in OpenSSH client):

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "C:\\Windows\\System32\\OpenSSH\\ssh.exe",
      "args": [
        "-T",
        "-o", "BatchMode=yes",
        "-i", "C:\\Users\\YOUR_USER\\.ssh\\whatsapp_vps_ed25519",
        "wa-mcp@YOUR_VPS_IP",
        "/home/wa-mcp/.local/bin/whatsapp-mcp",
        "serve"
      ]
    }
  }
}
```

**OpenAI Codex CLI (`~/.codex/config.toml`):**

```toml
[mcp_servers.whatsapp]
command = "ssh"
args = [
  "-T",
  "-o", "BatchMode=yes",
  "-i", "/Users/YOUR_USER/.ssh/whatsapp_vps_ed25519",
  "wa-mcp@YOUR_VPS_IP",
  "/home/wa-mcp/.local/bin/whatsapp-mcp",
  "serve"
]
```

> **Tip:** If you use an SSH key with a passphrase, load it into `ssh-agent`
> (macOS Keychain / Windows OpenSSH Agent / Linux `ssh-agent`) before starting
> the MCP client, because MCP clients cannot prompt for passphrases.

---

## 5. Method B: Connect Users via Remote HTTPS MCP Gateway

Use this when users should not have SSH access, or when connecting cloud AI
clients (Claude.ai remote MCP, ChatGPT custom connectors, or remote HTTP MCP
clients).

```text
Remote User / AI Client
        │  HTTPS + Authorization: Bearer <MCP_API_TOKEN>
        ▼
Caddy on VPS (:443, automatic Let's Encrypt TLS + auth check)
        │  http://127.0.0.1:8091 (loopback only)
        ▼
stdio-to-HTTP MCP Proxy (supergateway OR mcp-proxy)
        │  stdin / stdout
        ▼
whatsapp-mcp serve ──► messages.db + http://127.0.0.1:8080/api (bridge)
```

> **Security warning:** `whatsapp-mcp serve` has **no built-in HTTP
> authentication**. Never expose the proxy directly on `0.0.0.0`. Bind the
> proxy to `127.0.0.1` only, require TLS + strong Bearer/OAuth authentication
> in Caddy/Nginx, and keep `full_control: no` unless sending is strictly
> required.

### 5.1 Install a `stdio`-to-HTTP MCP Proxy on the VPS

Choose **one** proxy option below (Node.js or Python).

#### Proxy Option 1: `supergateway` (Node.js 18+)

Install Node.js LTS and `supergateway`:

```bash
# Install Node.js 22 LTS on Ubuntu/Debian
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# Install supergateway globally
sudo npm install -g supergateway
which supergateway
```

Create a `systemd` user unit at
`~/.config/systemd/user/whatsapp-mcp-gateway.service`:

```ini
[Unit]
Description=WhatsApp MCP Streamable HTTP Gateway (supergateway)
After=whatsapp-mcp-bridge.service
Wants=whatsapp-mcp-bridge.service

[Service]
ExecStart=/usr/bin/supergateway \
  --stdio "/home/wa-mcp/.local/bin/whatsapp-mcp serve" \
  --outputTransport streamableHttp \
  --host 127.0.0.1 \
  --port 8091 \
  --streamableHttpPath /mcp
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

#### Proxy Option 2: `mcp-proxy` (Python 3.10+ via `uv`)

If you prefer Python over Node.js:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
uv tool install mcp-proxy
which mcp-proxy
```

Create `~/.config/systemd/user/whatsapp-mcp-gateway.service`:

```ini
[Unit]
Description=WhatsApp MCP HTTP Gateway (mcp-proxy)
After=whatsapp-mcp-bridge.service
Wants=whatsapp-mcp-bridge.service

[Service]
ExecStart=/home/wa-mcp/.local/bin/mcp-proxy \
  --host 127.0.0.1 \
  --port 8091 \
  -- /home/wa-mcp/.local/bin/whatsapp-mcp serve
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

Enable and start whichever gateway unit you created:

```bash
systemctl --user daemon-reload
systemctl --user enable --now whatsapp-mcp-gateway.service
systemctl --user status whatsapp-mcp-gateway.service
```

### 5.2 Put Caddy in Front for HTTPS + Bearer Token Auth

Point an `A` DNS record (e.g. `mcp.yourdomain.com`) to your Hostinger VPS IP.

Install Caddy on Ubuntu/Debian:

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | \
  sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | \
  sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update && sudo apt install -y caddy
```

Generate a separate API token for remote MCP users (do **not** reuse
`bridge_token` from `config.yaml`):

```bash
head -c 32 /dev/urandom | base64
```

Edit `/etc/caddy/Caddyfile` (replace `mcp.yourdomain.com` and
`PASTE_MCP_API_TOKEN`):

```caddyfile
mcp.yourdomain.com {
    @unauthorized not header Authorization "Bearer PASTE_MCP_API_TOKEN"
    respond @unauthorized "Unauthorized" 401

    reverse_proxy 127.0.0.1:8091 {
        # Keep streaming / SSE connections unbuffered
        flush_interval -1
    }
}
```

Restrict `/etc/caddy/Caddyfile` permissions and reload Caddy:

```bash
sudo chmod 640 /etc/caddy/Caddyfile
sudo chown root:caddy /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

Verify that unauthenticated requests are rejected with `401`:

```bash
curl -i https://mcp.yourdomain.com/mcp
```

> **Private team alternative (no public port 443):** Install
> [Tailscale](https://tailscale.com) or WireGuard on the VPS and on each user's
> device. Bind Caddy or the proxy to the VPS's Tailscale IP so the endpoint is
> unreachable from the public internet.

### 5.3 User MCP Client Configs (Method B)

Give each authorized user:

- **Endpoint URL:** `https://mcp.yourdomain.com/mcp`
- **Bearer token:** `PASTE_MCP_API_TOKEN`

#### Claude Code (Native HTTP MCP — No Extra Client Libraries)

```bash
claude mcp add --transport http whatsapp https://mcp.yourdomain.com/mcp \
  --header "Authorization: Bearer PASTE_MCP_API_TOKEN"
```

#### Cursor (Native HTTP MCP — `~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "whatsapp": {
      "url": "https://mcp.yourdomain.com/mcp",
      "headers": {
        "Authorization": "Bearer PASTE_MCP_API_TOKEN"
      }
    }
  }
}
```

#### VS Code (Native HTTP MCP — `.vscode/mcp.json`)

```json
{
  "servers": {
    "whatsapp": {
      "type": "http",
      "url": "https://mcp.yourdomain.com/mcp",
      "headers": {
        "Authorization": "Bearer PASTE_MCP_API_TOKEN"
      }
    }
  }
}
```

#### Claude Desktop (via `mcp-remote` — Requires Node.js 18+ on User Machine)

If your Claude Desktop version only accepts local `stdio` servers in
`claude_desktop_config.json`, use `npx mcp-remote` to connect to the VPS URL:

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.yourdomain.com/mcp",
        "--header",
        "Authorization: Bearer PASTE_MCP_API_TOKEN"
      ]
    }
  }
}
```

#### Claude.ai Web & ChatGPT Custom MCP Connectors

- **Claude.ai (Web / Desktop Connectors):** Open **Settings > Connectors > Add
  custom connector** and enter `https://mcp.yourdomain.com/mcp`. Note that
  cloud connectors that require OAuth 2.1 (rather than static Bearer headers)
  need an OAuth-capable MCP gateway in front of the proxy (such as Cloudflare
  Access or an OAuth2 proxy).
- **ChatGPT (Developer Mode / Custom Connectors):** Add a custom MCP connector
  pointing to `https://mcp.yourdomain.com/mcp` with your configured auth scheme
  (OAuth or Bearer header, depending on your ChatGPT plan/connector settings).

---

## 6. Multi-User Deployments

Each `whatsapp-mcp` instance links **one** WhatsApp account (`session.db` and
`messages.db` inside one `store_dir`).

### Scenario 1: Multiple Users Sharing One WhatsApp Account

Example: a team accessing one company/support WhatsApp line.

- Run **one** `whatsapp-mcp` bridge and gateway on the VPS.
- Every authorized MCP user can read all chats in `messages.db`.
- Keep `full_control: no` if users only need search/read access.
- If sending is needed, configure `send_allowlist` and issue distinct tokens or
  SSH keys per user so you can revoke access individually.

### Scenario 2: Each User Has Their Own WhatsApp Account

Isolate each user completely so databases and sessions never mix:

1. Create one Linux user per person (e.g. `wa-alice`, `wa-bob`), or one
   container per user.
2. Give each user their own `config.yaml`, `store_dir`, and unique loopback
   `bridge_address` port:
   - `wa-alice`: `bridge_address: 127.0.0.1:8081`
   - `wa-bob`: `bridge_address: 127.0.0.1:8082`
3. Link each user's phone separately (`whatsapp-mcp link`) and run
   `whatsapp-mcp service install` + `sudo loginctl enable-linger <user>`.
4. For **Method A**, each user connects via SSH as their own Linux account. For
   **Method B**, run a separate gateway port per user (`127.0.0.1:8091`,
   `127.0.0.1:8092`) behind separate Caddy paths/subdomains and unique Bearer
   tokens.

## 7. Remote Media & File Caveat

Because `whatsapp-mcp` runs on the VPS:

- **`download_media`** downloads attachments into `store_dir` **on the VPS**
  and returns a VPS filesystem path (for example
  `/home/wa-mcp/.local/share/whatsapp-mcp/store/<chat>/<file>`). Remote users
  cannot open that path directly on their laptop unless you retrieve it via
  `scp`/SFTP or mount/serve it separately.
- **`send_file` and `send_audio_message`** can only send files that exist
  inside `media_dir` **on the VPS**.

## 8. VPS Security & Troubleshooting Checklist

- **Never open bridge port `8080` publicly:** `whatsapp-mcp bridge` refuses
  non-loopback `bridge_address` values by design; keep `ufw` blocking all ports
  except `22` (and `80`/`443` for Method B).
- **Separate tokens:** Never share `bridge_token` (used only between local
  `serve` and `bridge`) with remote MCP users—generate a separate token for
  Caddy/OAuth.
- **SSH hangs in MCP client:** Verify `-T` and `-o BatchMode=yes` are in
  `"args"`, that the host key is already in `~/.ssh/known_hosts`, and that the
  SSH key requires no interactive passphrase prompt.
- **Bridge stops after closing SSH:** Run `sudo loginctl enable-linger "$USER"`
  and check `loginctl show-user "$USER" | grep Linger`.
- **`systemctl --user` fails over SSH ("Failed to connect to bus"):** Export
  `XDG_RUNTIME_DIR="/run/user/$(id -u)"` or reconnect directly via SSH as the
  service user (`ssh wa-mcp@YOUR_VPS_IP`) rather than using `su`.
- **Gateway returns `502 Bad Gateway`:** Check both services on the VPS:

  ```bash
  whatsapp-mcp service status
  systemctl --user status whatsapp-mcp-gateway.service
  journalctl --user -u whatsapp-mcp-gateway.service -n 50 --no-pager
  ```
