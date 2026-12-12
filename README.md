# ULTIMATE ADMIN X

A server-authoritative admin system for a Roblox experience you own.

> **Current release: v1.0.0**
>
> This project uses normal Roblox `Script` and `LocalScript` instances. GitHub hosts the source files; Roblox Studio runs them. It does not use executor-only APIs or remote `loadstring()` execution.

## Features

- Dark admin interface with purple accents
- Draggable window; minimize and close controls
- `RightShift` hide/show shortcut
- Server-side UserId authorization for every command
- Player targeting: `me`, `all`, `others`, username, or display name
- Kick, persistent ban, and unban by UserId
- Bring and goto
- Freeze and unfreeze
- Heal, kill, and respawn
- WalkSpeed and JumpPower controls with server-side limits
- Workspace gravity and Lighting time controls
- Server announcements
- Server lock for new joins
- Spawn and clear simple test platforms
- DataStore-backed ban list (when API services are enabled)

## Installation

This first release is a simple two-script install. No manually-created RemoteEvents or GUI objects are required; the scripts create them.

1. Download the repository ZIP, or open the two files in `src`.
2. In Roblox Studio, create a **Script** in `ServerScriptService` named `UltimateAdminX_Server`.
3. Paste the contents of `src/UltimateAdminX_Server.lua` into it.
4. Create a **LocalScript** in `StarterPlayer > StarterPlayerScripts` named `UltimateAdminX_Client`.
5. Paste the contents of `src/UltimateAdminX_Client.lua` into it.
6. In the server script, replace `123456789` in `CONFIG.ADMINS` with your Roblox UserId.
7. Press **Play**. Press **RightShift** to hide/show the panel.

### Finding your UserId

Open your Roblox profile in a browser. Your numeric UserId is the number in the profile URL. Use the number, not your username.

## Commands

| Command | Example | Purpose |
|---|---|---|
| `help` | `help` | Show the command list |
| `kick PLAYER` | `kick Builderman` | Kick a non-admin player |
| `ban PLAYER` | `ban Builderman` | Add a persistent ban and kick |
| `unban USER_ID` | `unban 123456789` | Remove a stored ban |
| `bring PLAYER` | `bring me` | Bring target(s) to the admin |
| `goto PLAYER` | `goto Builderman` | Teleport admin near a target |
| `freeze PLAYER` | `freeze all` | Anchor target character roots |
| `unfreeze PLAYER` | `unfreeze all` | Unanchor target character roots |
| `heal PLAYER` | `heal me` | Restore target health |
| `kill PLAYER` | `kill Builderman` | Set target health to zero |
| `respawn PLAYER` | `respawn me` | Reload target character |
| `speed PLAYER NUMBER` | `speed me 32` | Set WalkSpeed (0–200) |
| `jump PLAYER NUMBER` | `jump me 100` | Set JumpPower (0–250) |
| `gravity NUMBER` | `gravity 100` | Set Workspace gravity (0–500) |
| `time NUMBER` | `time 18` | Set Lighting ClockTime (0–24) |
| `announce MESSAGE` | `announce Welcome!` | Send a server-wide announcement |
| `lock` | `lock` | Reject future non-admin joins |
| `unlock` | `unlock` | Allow new joins again |
| `spawnpart` | `spawnpart` | Spawn a simple anchored platform |
| `clearspawned` | `clearspawned` | Remove platforms spawned by this system |

## DataStore setup for bans

Persistent bans use `UltimateAdminX_Bans_v1`.

- Publish the experience before testing persistent DataStores.
- In Studio, enable **Game Settings → Security → Enable Studio Access to API Services** if you want Studio tests to access DataStores.
- DataStore requests can fail or be throttled. Check the Studio Output window for errors.
- The ban implementation is intentionally simple; add expiry, appeal, audit, and moderation safeguards before using it for a large public experience.

## Security notes

- The server script is the authority. The client GUI only sends command requests.
- The server checks the requesting player's UserId before processing any command.
- Client-side GUI visibility is not a permission check.
- The server validates command input and clamps movement/physics values.
- This starter intentionally does not expose arbitrary server-code execution.
- `lock` only affects players joining after the server is locked; it does not remove players already in the server.
- Admins are protected from kick/ban commands in this starter.

## Repository layout

```text
ULTIMATE-ADMIN-X/
├── README.md
├── LICENSE
├── .gitignore
└── src/
    ├── UltimateAdminX_Server.lua
    └── UltimateAdminX_Client.lua
```

## Roadmap

Potential next additions include rank tiers, command autocomplete, command history, searchable category pages, moderation logs, timed bans, server settings persistence, and more visual/client-only tools. These are not included in v1.0.0.

## License

MIT. See [LICENSE](LICENSE).
