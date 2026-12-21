![MiniJoy](banner.png)

**Lightweight map voting, bans and admin tools for BeamMP servers.**

MiniJoy runs entirely on the server. Players don't download anything, so it costs them zero FPS. Everything is done through in-game chat, with an optional control panel in the server console.

## Features

- **Map voting:** players type `/vmap <number>`, and the map changes once a majority agrees
- **Bans that stick:** bans are tied to the player's BeamMP ID, so renaming doesn't get around them
- **Ban-evasion alerts:** online admins get told in chat when a banned player tries to rejoin under a new name
- **Guest blocking:** players without a BeamMP account are turned away (can be switched off)
- **Admin tools in game chat:** force a map (with your own 0-60s countdown), cancel a change, kick, ban, unban, and check server status
- **Simple map list:** add maps to `maps.txt`, no code editing needed, and reload it without a restart
- **Outdated map tracking:** set your BeamNG game version, and maps tagged for an older version get flagged
- **Safe map changes:** every file is checked before anything is touched, so a failed change leaves the server as it was
- **Console control panel:** status, maps, players, bans and admins in tidy tables, with a plain-text style picked automatically on Windows servers

## Screenshots

**Startup health check:** shows at a glance that everything loaded

![Startup banner](screenshots/startup.png)

**`mj maps`:** every map with its status, outdated maps flagged, and live votes

![Map list](screenshots/maps.png)

**`mj status`:** vote progress and countdown

![Status](screenshots/status.png)

<details>
<summary>More screenshots</summary>

**`mj help`:** the control panel

![Help](screenshots/help.png)

**`mj players`:** who's online, with roles and votes

![Players](screenshots/players.png)

**Windows console style:** the startup banner on a Windows server (plain text for the CMD window)

![Simple style](screenshots/startup-simple.png)

</details>

## Install

1. Stop your BeamMP server.
2. Download **`MiniJoy-v0.4.0.zip`** from the [latest release](https://github.com/Bulletz4Me/MiniJoy/releases/latest).
3. Unzip it and copy the `Resources` folder into your server folder (the one with `ServerConfig.toml`). MiniJoy goes in `Resources/Server/MiniJoy`.
4. Start the server. The MiniJoy banner shows in the console.

MiniJoy restarts the server to change maps, so your host needs to restart it automatically after it stops. Most panels do this by default.

### ⚠️ Host compatibility

MiniJoy changes maps by editing the `Map` line in `ServerConfig.toml` and restarting the server. Some hosts rewrite `ServerConfig.toml` every time the server starts, using the map set in their control panel (often a "Map" box on the panel's startup or settings page). On those hosts, the panel's map overwrites MiniJoy's change, so the server always comes back on the same map and map voting won't work.

- Check your panel for a Map setting. If you can turn it off, leave it blank, or stop the panel from rewriting the config, MiniJoy will work.
- If your host always forces its own map, map changes won't stick there. Bans, kicks and the other admin tools still work.
- **Quick test:** as an admin, type `/forcemap` with another map's number. If the server comes back on the old map, your host is overriding it.

## Adding maps

1. Put each modded map's zip in `Resources/Maps`. MiniJoy creates this folder on first start if it's missing.
2. Add one line per map to `Resources/Server/MiniJoy/maps.txt`:
   ```
   Name (0.41 Fixed) | /levels/<folder>/info.json | MapFile.zip
   ```
   The `<folder>` must match the map's folder name inside the zip. Stock maps like West Coast USA don't need a zip.
3. Type `/reloadmaps` in game (admins), or `mj reloadmaps` in the console.

**Tips**
- Add new maps at the **bottom** of the file. Map numbers follow the order of the file.
- The text in brackets sets the map's status colour in the console: `Fixed` or `working` is green, `untested` is yellow, `broken` is red.
- Set `Game version = 0.41` near the top of `maps.txt` to your BeamNG version. Maps tagged with an older version, like `(V0.39 Fixed)`, show as outdated until you re-test them and update their tag.

## Settings

`Resources/Server/MiniJoy/settings.txt` is created on first start:

```
Allow guests = no
Console style = auto
```

**Allow guests**
- `no` (default): players without a BeamMP account are turned away with a message asking them to sign in. Recommended, because bans can't stick to guests (they have no BeamMP ID).
- `yes`: anyone can join.

**Console style**
- `auto` (default): picks for you. The Windows style on a Windows server, the Linux style everywhere else.
- `linux`: boxes, the block logo and colours. For Linux servers and hosting panels like Pterodactyl.
- `windows`: plain text with no special characters or colours. For servers running on Windows, where the Command Prompt (CMD) window shows boxes as `?` or junk like `←[93m`.

After editing, type `/reloadmaps` in game (admins) or `mj reloadmaps` in the console. No restart needed.

**Updating MiniJoy keeps your settings.** When a new version adds options, MiniJoy adds them to your `settings.txt` with their defaults and refreshes the notes, but never changes a value you've already set.

> BeamMP also has its own `AllowGuests` setting in `ServerConfig.toml`. The two work together: guests only get in if **both** allow them, so turning either one off is enough.

## Make yourself admin

While you're online, type this in the **server console**:
```
mj setadmin <your name>
```
Then type `/modhelp` in game to see the admin commands. Admins are saved with their BeamMP ID, so someone using your name can't pretend to be you. Guests can't be admins.

## Commands

### Players

| Command | What it does |
|---|---|
| `/maps` | List the maps and their numbers |
| `/vmap <number>` | Vote for a map |
| `/votes` | See the current votes |
| `/cancelvote` | Remove your vote |
| `/cancel` | Cancel a map change countdown, if you started the vote for that map |

### Admins (in game chat)

| Command | What it does |
|---|---|
| `/modhelp` | List the admin commands |
| `/status` | Current map, votes, countdown and admins online |
| `/forcemap <number> [seconds]` | Change to a map. Countdown is 0-60 seconds (default 60, `0` = right away) |
| `/cancel` | Cancel any map change, or clear all votes |
| `/kick <name> [reason]` | Kick a player |
| `/ban <name> [reason]` | Ban a player |
| `/unban <name or ID>` | Remove a ban |
| `/bans` | List the bans |
| `/reloadmaps` | Reload `maps.txt` and `settings.txt` after editing them |

### Server console

Type `mj help` to see the full control panel. Some useful ones:

| Command | What it does |
|---|---|
| `mj help` | Control panel with status and every command |
| `mj maps` | Map list with status, outdated maps and live votes |
| `mj status` | Vote progress and countdown |
| `mj players` | Who's online, with IDs and roles |
| `mj setadmin <name>` | Make an online player admin |
| `mj removeadmin <name>` | Remove an admin |

## Files

All in `Resources/Server/MiniJoy/`:

| File | What it holds |
|---|---|
| `main.lua` | The mod itself |
| `maps.txt` | Your map list and game version |
| `settings.txt` | Server settings, like allowing guests (created automatically) |
| `mini_admins.txt` | Admins (created automatically) |
| `bans.txt` | Bans (created automatically) |

## License

MiniJoy is licensed under the [PolyForm Strict License 1.0.0](LICENSE), with an extra permission to edit its settings files. In short:

- ✅ Use MiniJoy on your server for free
- ✅ Edit `maps.txt`, `settings.txt`, `mini_admins.txt` and `bans.txt` to set it up
- ❌ Sell it or use it for commercial purposes
- ❌ Share or re-upload copies of it (download it from this repo)
- ❌ Change its code

The [LICENSE](LICENSE) file has the full terms. For anything else, ask the author.
