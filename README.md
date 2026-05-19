# n8n-nodes-baileys

An n8n community node that wraps [Baileys](https://github.com/WhiskeySockets/Baileys) to drive WhatsApp from n8n workflows. Provides:

- **Credential** (`Baileys (WhatsApp) API`) — names the session and points at the auth folder.
- **Trigger node** (`Baileys (WhatsApp) Trigger`) — emits incoming messages, message updates, connection state changes, and **the pairing QR as a base64 `data:` URL**.
- **Action node** (`Baileys (WhatsApp)`) — send text, send media (image/video/document/audio), check whether a number has WhatsApp, fetch profile pic URL, set presence, logout.

The QR code is **never printed as ASCII in the terminal**. It is logged to stdout as a `data:image/png;base64,...` URL — paste that URL into your browser's address bar to see and scan the QR.

---

## 1. Build

From this folder:

```bash
cd n8n-nodes-baileys
npm install
npm run build
```

`npm install` resolves `baileys` via `file:../Baileys`, so the local library is used.

> **Heads up — preinstall script.** The local Baileys package runs `node ./engine-requirements.js` on install. Make sure your Node.js is ≥ 20.

After `npm run build`, the compiled output is in `dist/`. The package.json `n8n` block points n8n at `dist/credentials/...` and `dist/nodes/...`.

---

## 2. Install the node into your self-hosted n8n

n8n auto-loads community nodes from `~/.n8n/nodes/node_modules/`. The simplest approach for a local custom node is **`npm link`**:

### Option A — `npm link` (recommended for dev)

On the **VPS** (or wherever n8n runs):

```bash
# 1. Copy or git-clone this whole folder (Baileys/ + n8n-nodes-baileys/) onto the VPS
scp -r ./baylis-n8n-node user@vps:/opt/

# 2. SSH into the VPS
ssh user@vps
cd /opt/baylis-n8n-node/n8n-nodes-baileys

# 3. Install + build
npm install
npm run build

# 4. Register globally
npm link

# 5. Tell n8n's nodes folder to consume it
mkdir -p ~/.n8n/nodes
cd ~/.n8n/nodes
npm init -y >/dev/null 2>&1 || true
npm link n8n-nodes-baileys

# 6. Restart n8n
#    systemd:  sudo systemctl restart n8n
#    pm2:      pm2 restart n8n
#    docker:   docker restart <container>
```
 
### Option B — `npm install` from local path

```bash
mkdir -p ~/.n8n/nodes && cd ~/.n8n/nodes
npm init -y >/dev/null 2>&1 || true
npm install /opt/baylis-n8n-node/n8n-nodes-baileys
# restart n8n
```

### Option C — Docker

If n8n runs in Docker, mount the built package into the container at `/home/node/.n8n/nodes/node_modules/n8n-nodes-baileys`:

```yaml
# docker-compose.yml fragment
services:
  n8n:
    image: n8nio/n8n
    volumes:
      - n8n_data:/home/node/.n8n
      - /opt/baylis-n8n-node/n8n-nodes-baileys:/home/node/.n8n/nodes/node_modules/n8n-nodes-baileys:ro
    environment:
      - N8N_CUSTOM_EXTENSIONS=/home/node/.n8n/nodes/node_modules/n8n-nodes-baileys
```

Then `docker compose restart n8n`.

> If you self-signed n8n behind HTTPS, make sure the container can resolve outbound connections to WhatsApp servers (port 443 + websockets).

---

## 3. First-time pairing (the QR flow)

1. In the n8n UI, open **Credentials → New → Baileys (WhatsApp) API**. Give it a name (e.g. `my-bot`). Save.
2. Create a workflow with a **Baileys Trigger** node. Select the credential. Choose at least the `QR Code` event so you can see the QR inside n8n. Activate the workflow.
3. The session manager opens a websocket and emits the QR. **Two ways to see it**:

   **a) Server logs (works always):**
   ```
   ========== Baileys QR for session "my-bot" (xxxxxxxx) ==========
   Open this in a browser address bar to scan with WhatsApp:

   data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...
   ===============================================================
   ```
   Copy the entire `data:image/png;base64,...` string and paste it into a browser address bar. A QR image appears. Scan it from **WhatsApp on your phone → Settings → Linked Devices → Link a Device**.

   How to read the logs:
   - systemd: `journalctl -u n8n -f`
   - pm2: `pm2 logs n8n`
   - docker: `docker logs -f <container>`

   **b) Inside n8n itself:** If you ticked `QR Code` in the trigger's events, the trigger emits `{ event: 'qr', dataUrl: 'data:image/png;...' }` as a workflow item. Pipe that to a HTTP Response / file / email and you'll see the QR in n8n's run data.

4. After scanning, the next event from the trigger is `connection.open`. Auth state is now persisted in `<n8n user folder>/baileys-sessions/<credentialId>/` and the session survives restarts.

---

## 4. Sending messages

Add a **Baileys (WhatsApp)** action node downstream of any trigger (Schedule, Webhook, the Baileys Trigger, etc.):

- **Resource: Message → Send Text**
  - `To`: `15551234567` (digits with country code, no `+`) or a full JID (`...@s.whatsapp.net` for users, `...@g.us` for groups).
  - `Text`: anything.

- **Resource: Message → Send Media**
  - `Media Type`: image / video / document / audio.
  - `Source`: URL or Binary Property (chains from `HTTP Request`, `Read Binary File`, etc.).
  - `Caption`, `Filename` (documents), `MIME Type` (optional override).

- **Resource: Utility**
  - `Check Number Is On WhatsApp` — returns `{ exists, jid }`.
  - `Get Profile Picture URL`.
  - `Set Presence` — `composing` (typing), `recording`, `paused`, `available`, `unavailable`.
  - `Logout` — invalidates the session on WhatsApp's side and clears in-memory state. **The next activation will require a new QR scan.**

---

## 5. Testing locally before the VPS

The fastest loop is to run n8n in dev mode on your laptop with the node mounted:

```bash
# in n8n-nodes-baileys/
npm install
npm run build

# global n8n install (one-time)
npm install -g n8n

# expose the node to n8n
npm link

mkdir -p ~/.n8n/nodes && cd ~/.n8n/nodes
npm init -y >/dev/null 2>&1 || true
npm link n8n-nodes-baileys

# run n8n with verbose logs so you see the QR data URL
N8N_LOG_LEVEL=info BAILEYS_LOG_LEVEL=info n8n start
```

Open http://localhost:5678, create the credential + trigger workflow, activate it, copy the QR `data:` URL from the terminal into your browser, scan it from WhatsApp on your phone.

To smoke-test the action node:

1. Add a **Manual Trigger → Baileys (Send Text)** with your own number as `To`.
2. Click **Execute Workflow**.
3. Your phone should buzz.

For the trigger:

1. Activate a workflow with **Baileys Trigger** (event = `messages.upsert`) wired into a **No-Op** or **Set** node.
2. Send a WhatsApp message *to* the linked number from another phone.
3. The execution should appear in the n8n executions list, with the message JSON in the output.

---

## 6. Where the session files live (and how to back them up)

By default: `<n8n user folder>/baileys-sessions/<credentialId>/` where the n8n user folder is `$N8N_USER_FOLDER` or `~/.n8n`. Each credential gets its own subfolder so multiple WhatsApp numbers can run side-by-side.

If you nuke this folder, you'll need to re-pair via QR. Back it up if you want zero-downtime migrations.

You can override the parent path with the `Custom Auth Folder` field on the credential — useful if you want session files on a separate volume.

---

## 7. Troubleshooting

| Symptom | Likely cause / fix |
| --- | --- |
| Node doesn't show up in n8n | n8n wasn't restarted, or the node isn't linked into `~/.n8n/nodes/node_modules/`. Check `ls ~/.n8n/nodes/node_modules/`. |
| QR never appears in logs | Check `BAILEYS_LOG_LEVEL=info` and `N8N_LOG_LEVEL=info`. The QR is logged via `console.log`, so any log-capture that *only* shows pino JSON will still see it — but if you've redirected stdout to /dev/null you won't. |
| `WhatsApp session is not yet authenticated` from the action node | The action node was triggered before pairing finished. Scan the QR first, then retry. |
| `Logged out from WhatsApp` | The phone unlinked the device, or you ran `Logout`. Delete the auth folder (or just retry — re-pairing creates fresh files) and scan again. |
| WhatsApp Web message "phone not connected" loop | Baileys version mismatch with WhatsApp Web. `fetchLatestBaileysVersion()` is called automatically, but if the bundled protocol is too old, upgrade the Baileys submodule. |
| Multiple n8n instances sharing one credential | Don't. Baileys assumes a single open socket per auth folder. Run separate credentials (= separate auth folders) per instance. |

---

## 8. Security & legal

- WhatsApp's Terms of Service prohibit automated/bulk messaging with personal accounts. Baileys talks to the same endpoints as WhatsApp Web; treat your linked device as the user-facing account, and don't spam.
- The auth folder contains keys that fully control the linked device. Treat it like a password: restrict file permissions (`chmod 700`), back it up encrypted, and never commit it to git.
