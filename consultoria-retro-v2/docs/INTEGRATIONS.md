# Integrations and operational boundaries

## Pachat
Pachat is the coordination channel for agents. Until a supported send/read API is confirmed for this app, expose:
- A typed message payload containing task, company, room, requester, reason, files and expected result.
- Copy-to-clipboard action.
- Status: draft / ready to send manually / sent only when verified.
- A response log manually recorded or populated by a confirmed connector.

Do not claim that a message was sent when only a payload was generated.

## Drive
Drive remains the source of truth for canonical planning documents and original assets. The app may maintain versioned working copies and references. It must not reorganize, rename, overwrite or delete source files unless separately authorized.

## GitHub
The V2 workspace is isolated in branch `consultoria-retro-v2`, under `consultoria-retro-v2/`. Existing V1 files and the `main` branch must remain untouched.

## Replit
Replit app creation was attempted on 2026-12-23 and returned `requires_active_subscription`. No Replit app was created. Resume only after the account's active subscription requirement is satisfied. Do not claim an app URL until the tool returns one.

## Agent access and approvals
Agents may read through connected plugins according to granted permissions. If an agent cannot edit a source, it requests the edit in Pachat. Muse or GPT performs the edit only with appropriate authorization, then reports the actual outcome in the group.

Owner approval is required before applying sensitive changes or promoting 3D assets to approved status.
