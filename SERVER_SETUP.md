# AI Build relay 0.3.6

The relay runs with Node.js built-ins on the existing Script Yard VM. No npm dependencies are required. Node 22 or newer is required by the supplied updater. The active public API base is `https://www.script-yard.com/forgeai`; the Node listener stays on loopback behind the HTTPS proxy.

## Update

Place `server.mjs`, `update-server.sh`, and `UPDATE_SERVER.txt` together on the VM and run:

```sh
sudo bash update-server.sh
```

The updater targets `/opt/forgeai` and `forgeai.service`. It checks syntax, backs up the old server/environment/state, installs the file, restarts the service, and verifies version 0.3.6 and owner authentication availability. Failure triggers an attempted rollback. Existing API credentials, owner token, quotas, receipts and accepted-request records are preserved. Never replace the populated `.env` with the public example.

```sh
curl --fail http://127.0.0.1:3000/health
curl --fail https://www.script-yard.com/forgeai/health
```

Health should report `ok:true`, `relayVersion:"0.3.6"`, `model:"gpt-6.2-sol"`, and `adminEnabled:true` when an owner token is configured. Health consumes no model request; it does not prove model billing/access or game construction.

## Configuration

| Variable | Use |
|---|---|
| `OPENAI_API_KEY` | Private OpenAI project key, server only. |
| `HOST` / `PORT` | `127.0.0.1` and local port 3000 by default. |
| `FORGE_STATE_FILE` | Private durable quota, receipt, player, review and analytics state. Keep backups private. |
| `FORGE_MEMORY_STATE_FILE` | Separate UserId-keyed chat history. Defaults to the quota state path plus `.memory.json`. |
| `FORGE_DAILY_REQUEST_LIMIT` | Public daily accepted-request ceiling, default 100. Owner authorization bypasses the public allowance, not provider charges. |
| `FORGE_ADMIN_TOKEN` | Private random owner token, 32вЂ“256 characters without whitespace. Empty disables owner endpoints. |
| `FORGE_TRUST_LOCAL_PROXY` | Enable only for a trusted loopback proxy that overwrites the real-client-IP header. |
| `FORGE_TRUST_CLOUDFLARE_TUNNEL` | Only for a directly connected local cloudflared deployment. Disabled on this VM. |

Protect `.env` with mode 600 and the service account. The update script writes the active owner token to `/opt/forgeai/admin-token.txt` with root-only permissions. Enter it in the compact client Admin section. The name field is a local label, not authentication. Never put either credential in public Lua, GitHub, screenshots, chat exports or logs.

The existing Angie HTTPS host proxies `/forgeai/` to `127.0.0.1:3000/`, strips that prefix, sets trusted real-client-IP headers, allows a 256 KiB body and 330-second proxy timeout, and disables access logging for that location. The exact `/forgeai/v1/memory/write` route permits a 5 MiB transport body for complete history. The public website and other routes stay separate. Do not expose port 3000 directly or disable TLS verification.

## Models

The public default is GPT-6.2 Sol. Authenticated owner model discovery intersects API-account access with the relay's supported Responses/structured-output families. GPT-6.3 Astra and GPT-6.2 Sol are supported with low/medium/high/xhigh/max reasoning; invalid combinations are rejected. Existing model choices are retained by the client. Ordinary inference is bounded to 120 seconds upstream/135 seconds client; owner inference to 300/315 seconds. Selecting the 32,768-token owner limit on an asynchronous request allows 600/615 seconds. The proxy must accommodate those limits. No automatic inference retry occurs after an uncertain submission.

The relay can process 15 players’ AI requests at the same time, with one active request per player. Clients can request asynchronous chat with `async: true`. They use `POST /v1/chat/result` to check the original request and retrieve its result, including after a dropped connection. Existing synchronous clients can still use `/v1/chat`.

## Sharing and analytics

The new client shows the notice and independent choices before Open. New defaults are On, saved Off choices remain Off, and no content/analytics collector starts before that action. The service processes ordinary AI input for inference even when retention sharing is Off.

Usage events use a strict allowlist of event types, model names, numeric durations/counts, and fixed error categories. They contain no prompt, code, arbitrary metadata or raw errors. The service persists at most 10,000 usage events globally, 1,000 per player and 5 MiB. AI/public content history has a separate limit of 5,000 entries globally, 500 per sharing player and 8 MiB. Both expire after 30 days; reaching a cap evicts older records sooner. Repeated snapshots are deduplicated.

AI review uploads contain bounded recent user/assistant messages only when that sharing choice is enabled or the user explicitly submits a review. Public-chat uploads contain only messages delivered on public `RBXGeneral`, with no whisper/team/private/system/history collection. Existing rolling chat snapshots expire after ten minutes; the separately consented history follows the 30-day cap.

Turning a category Off requests deletion of that category's current data and history. Failed/offline withdrawal can only complete when a later request reaches the server. Backups are outside active-record deletion and require a separate retention policy. Player IDs, names, server locations, event claims and messages are client-reported, not independently authenticated Roblox identity. Network identifiers used for quota safeguards are hashed; raw IPs are not stored in the relay state.

`POST /v1/analytics/share` accepts the explicit usage choice and bounded events. `POST /v1/admin/analytics` requires the existing owner token and owner player ID and returns summaries plus paginated records; request content categories explicitly to read shared messages. The AI-review and public-chat routes maintain their independent consent checks. The authenticated Shared activity browser uses these owner endpoints. `/v1/admin/analytics/users` returns the bounded player roster; new clients report their choices after Open, with per-choice timestamps and unknown state when no explicit report exists.

## Automatic UserId history

`POST /v1/memory/read` accepts `playerId`. `/v1/memory/write` accepts `playerId`, `baseRevision` and `data` containing `globalMemory`, `chats` and optional `activeChatId`. Each chat contains its ID, title, memory, timestamps, messages and optional staged plan/attempt marker. A revision mismatch returns 409 and preserves stored content. The client restores history after Open, merges local changes and writes automatically. `/v1/memory/clear` is a revision-checked API operation; the interface has no new manual synchronization controls.

These routes intentionally associate data using a reported UserId without authentication. Replies identify the data as shared and identity as unverified. Anyone submitting the same ID can read or alter it. Do not describe this as a secure account or store credentials here. It is separate from sharing analytics and has no owner roster endpoint.

Storage is bounded to 100 chats, 200 messages per chat, 12,000 characters per text value, 4 MiB per profile, 500 profiles and 128 MiB globally. Oversized writes are rejected without truncating accepted history. Writes are rate-limited to five seconds per player. History remains until cleared; it does not use the analytics 30-day expiration. Both this file and the quota/analytics file are preserved and backed up by the updater. Keep server backups private.

## Deploy separately from the client

Publishing `loader.lua`, configuration and the versioned bundle to GitHub updates the client. Updating `server.mjs` on the VM updates the service. They are separate actions. Retain immutable old bundles for cached compatible loaders, and keep the executor's `forgeai` folder for local state. Public release archives contain only allowlisted source/configuration/docs and no populated secrets.
