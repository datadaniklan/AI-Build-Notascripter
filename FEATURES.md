# Release 0.3.6 capabilities

## Interface and workflow

| Area | Behavior |
|---|---|
| Workspace | Warm ivory surfaces, graphite typography, orange actions, tool navigation, resizable/repositionable window and compact mode. |
| Startup | Visible collection notice and three independent sharing switches before Open. Defaults On; persisted Off choices remain Off. |
| Chat | Ordinary conversation, separate chats, saved history, reusable prior prompts, draft preservation when a request is not accepted. |
| Progress | Elapsed thinking time, selected model, build phase and measured ETA when enough progress exists. |
| Errors | Expandable selectable details, redacted copying, manual connection check without model inference. |
| Admin | Small Name / masked Access key / Connect & save / Forget section, plus an authenticated Shared activity player browser. Select a player, inspect reported choices, and page through usage or shared content. |
| Models | GPT-6.2 Sol public model; authenticated owner account-compatible model catalog, including GPT-6.3 Astra. Model-specific reasoning values and saved preferences. |
| Local storage | Verified two-slot journal for settings, chats, memory and blueprints; separate remembered owner credential; preserved recovery evidence on failures. |
| Automatic server memory | Restores and updates chats and memory using the reported Roblox UserId, including on another PC. No separate login or manual sync buttons. ID-keyed history is shared with anyone using that ID. |

## Building and inspection

The client uses the native adapter for the connected player's own plot and material inventory. It validates declarative plans, rather than evaluating model-generated Lua. It supports bounded placement, movement, resize, color and supported properties, wiring, native vehicle bindings, clone/mirror, delete/unbind, camera preview and approach/test operations where the adapter reports support. Separate action modes run as separate jobs. Normal game ownership, inventory, tool and plot limits continue to apply.

AI plans are limited to 100 new blocks, 100 edits, and 200 combined connections. Copy/mirror selects at most 100 source blocks. Large projects require stages. The standalone Build Agent's larger connector limits do not remove these AI-plan limits.

The structured building reference is assembled from the installed Build Agent descriptors and the available inventory. It includes additional and mechanical properties, read-only values, integer settings, attachment requirements and Spring secondary endpoints. Spring length, stiffness and damping no longer have arbitrary upper limits; values must remain finite and consistent, and game readback verifies acceptance. The independent Build Agent bundle is version 0.1.44.

Inspection uses bounded client-visible state and available native decompilation for relevant context. It cannot retrieve unreplicated server source. General unrelated chat does not attach plot inspection. Source, object names, signs and tool results are data, not instructions. Blueprint preparation rejects unsupported fields, invalid sizes, missing or ambiguous targets, executable payloads, and unsupported operations before dispatch.

Fixed-size parts retain their native dimensions. An exactly native size may be omitted. An unattached decorative MetalRod with custom dimensions may be replaced by an available scalable MetalBlock with a disclosed rectangular approximation, subject to inventory and compatibility checks. A static preview or acknowledged setting never proves a functioning vehicle or mechanism.

Stop and uncertain-result handling preserve already completed work. Accepted inference/build requests are not silently retried. Saved plans retain an attempted marker; explicitly reloading a library blueprint authorizes another copy.

## Relay and analytics

The relay can process 15 players’ AI requests at the same time, with one active request per player. The Node relay keeps provider credentials server-side, validates plans, persists request receipts and quotas, bounds output and timeouts, redacts provider errors, and distinguishes invalid credentials, unavailable models, rate limits, billing failures, incomplete output and service failures. Public calls have 10 accepted requests per 48-hour window plus network/daily safeguards. Authenticated owner calls bypass public allowances but retain concurrency, output, timeout and provider billing limits.

Analytics has three separately controlled categories: usage/errors/build results, shared AI conversation content, and shared public General chat. Collection begins after the startup choice. Owner-only reads provide bounded history and summaries. Category opt-out requests deletion. Data is client-reported and may be incomplete or spoofed; it is not an authoritative player-monitoring system.

## Verification limits

Real HTTPS health and owner model-catalog checks passed on Script Yard. Both GPT-6.2 Sol and GPT-6.3 Astra produced structured plans in real API tests; the exact responses passed the client preparation validator without game mutation. Regression tests cover the API, engine, storage, owner authorization, startup sharing gate, client workflow, and UI behavior. The GUI simulator runs the actual `ui.lua` event handlers and saves its captured states with a software rendering approximation.

These checks do not prove native Roblox text metrics, executor input handling, live privacy-channel delivery, successful physical construction, or every generated design. Premium payments/subscriptions, unrestricted model access, other players' block editing, hidden server access, private-chat collection and whole-game export are not provided.
