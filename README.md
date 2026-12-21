# AI Build by Notascripter

Version **0.3.7** is a chat and building workspace for your own Build A Boat For Treasure plot.

## Start

Use the same launcher:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/datadaniklan/AI-Build-Notascripter/main/loader.lua?ai_build_refresh="..game:GetService("HttpService"):GenerateGUID(false)))()
```

HTTP requests, `loadstring`, and executor workspace file access are required. The launcher checks the downloaded release's version, byte count, build header, SHA-256, and compilation. Keep your existing `forgeai` folder to preserve chats, saved blueprints, window position, and preferences.

Review the notice and three sharing switches before opening. New preferences start enabled; each saved Off choice remains Off. Collection starts after you click **Open with selected sharing**. You can also change the switches later in Settings.

## Chat and build

The public model is **GPT-6.2 Sol**. Ordinary chat works without a build plot. For building, join BAFT, keep your own plot unlaunched and Share Blocks off, then describe the next stage. Review the proposed plan and preview before choosing **Build current plan**. The preview does not prove that game physics or mechanics will work.

Drafts remain in the composer when a request is rejected before acceptance. Use **Use prompt** on a prior user message to edit and send it again. The progress display shows elapsed time and the selected model. Expand status details to read an error, copy redacted details, or **Check connection** without spending an AI request.

Chats, project memory, blueprint library, preview, supported building operations, Stop, local persistence, and model controls remain available. Stop prevents further work; a game request already sent can finish, and completed parts remain. Uncertain actions are never silently replayed.

The relay can process 15 players’ AI requests at the same time, with one active request per player. For longer requests, the client checks the status of the original request and retrieves its reply when ready. Each prompt is submitted once. Stop releases the chat controls immediately and asks the server to cancel the current request. For owner builds using Max reasoning, Settings offers an explicit 32,768-token response limit. Reasoning and the final plan share that budget.

## Automatic memory

After **Open**, AI Build automatically restores chat history and memory for the reported Roblox **UserId** and updates it in the background as you chat. Using the same UserId on another PC restores the same history. There is no separate login, Save, Load, or Sync action for server history. The server-memory choice is visible before opening and on the Memory page; saved Off preferences remain Off. Keeping chat history must also be enabled.

This is shared ID-keyed history: anyone submitting the same UserId can read or change it. It is not private account authentication. Chat messages, chat summaries, global notes and staged plans are stored separately from analytics. Admin credentials and executor files are not included. Imported plans never run automatically. Concurrent changes preserve differing conversations as separate branches rather than silently replacing them. Local records remain available if the service fails or a size limit is reached.

The AI receives a structured building reference from the current Build Agent modules: available blocks, editable properties, required mounts, endpoints, placement, scaling and wiring rules. Spring target/minimum/maximum length, stiffness and damping have no artificial upper cap; finite values, minimums, valid intervals and the game's own acceptance still apply. The adapter checks the actual value returned by the game.

## Admin

Open the small **Admin** section, enter your **Name** and **Access key**, then select **Connect & save**. Name is a local label. Access key means the private owner token issued by this relay, not an OpenAI API key. Server authentication is still required.

After successful authentication, the name and owner token are remembered locally, including when chat autosave is Off. **Forget** removes the saved token and disconnects. The name is a preference; the token is stored separately in `forgeai/admin_8093680942.key`. Deleting the executor workspace, switching PCs, or clearing these files removes that remembered state. The file is not encrypted.

The authenticated owner's **Models** page lists compatible models available to the server's API account, including **GPT-6.3 Astra** and **GPT-6.2 Sol** when available. Model and reasoning selections are saved. An unavailable selection produces an error without silently changing models. Existing saved model choices are retained.

Open **Admin → Players** and select a player. Enter a whole number from **1 to 100** under **Extra messages**, then click **Give messages**. You can do this while the player is offline. Click **Join server** to join a player who has recently reported a server you can enter. Use **Refresh** to update the list.

Open **Shared activity** to browse players who have reported sharing. Select a player to see their reported sharing choices, timestamps, usage and build results, or choose **AI conversations** / **Public chat** for enabled shared content. Refresh and Load more request bounded pages. Missing or expired data is shown as unavailable, and a reported sharing setting is not proof the player is currently online.

## Sharing

All three choices are independent and visible before opening:

| Switch | What can be sent after Open |
|---|---|
| Usage and build analytics | App/request/build events, model, durations, counts, and fixed error categories. No message text or raw errors in these events. |
| AI conversations | Bounded recent messages from conversations submitted for sharing, including prompts and AI replies. |
| Public server chat | New successful public `RBXGeneral` messages delivered to the sharing client. No whispers, team chat, private messages, system messages, or earlier chat history. |

The operator can read enabled records through authenticated server endpoints. Data is client-reported; it is not verified Roblox identity, server attendance, or every action in the game. A player with sharing Off does not contribute that category. Ordinary API inference still processes its input to return an answer; sharing is the separate retention/review feature.

Analytics history expires after 30 days and is also bounded by per-player, total-count, and byte limits. Periodic content snapshots are deduplicated. A disabled switch stops its collector and requests deletion of that category's retained history. A network failure can delay remote deletion. Private server backups have their own lifecycle. See [SERVER_SETUP.md](SERVER_SETUP.md) for precise limits.

## Service and verification

The configured service is **https://www.script-yard.com/forgeai**. The OpenAI key stays in the server's private environment. Neither the public loader, client bundle, configuration, nor GitHub repository contains that key or a populated owner token.

Real requests to GPT-6.2 Sol and GPT-6.3 Astra returned HTTP 200 and five-block table plans. Both captured plans passed the actual client's preparation validator with no game dispatch. Local tests cover API failures, consent, persistence, authorization, duplicate protection, and UI interaction. The GUI simulator executes the real UI module with mocked Roblox services and saves screenshots of its states. Native Roblox rendering, executor behavior, and physical build results still require live checks.

See [FEATURES.md](FEATURES.md), [SERVER_SETUP.md](SERVER_SETUP.md), and [UPDATE_SERVER.txt](UPDATE_SERVER.txt). This independent preview is not an official Roblox, BAFT, OpenAI, or Dex product. Obfuscation is reversible source packaging; credentials are protected by keeping them off the client.
