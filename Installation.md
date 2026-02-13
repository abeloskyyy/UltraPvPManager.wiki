# Installation & Setup

## Requirements
Before installing Ultra PvP Manager, ensure your server meets the following requirements:
- **Server Software:** Spigot, Paper, or Purpur (1.16 - 1.20+ recommended).
- **Java Version:** Java 16 or higher.

## Installation Steps
1. **Download** the `UltraPvPManager.jar` file.
2. **Stop** your server completely.
3. Place the `.jar` file into your server's `plugins/` folder.
4. **Start** your server.
5. The plugin will generate a default `config.yml`, `messages.yml`, `arenas.yml`, and `kits.yml`.

## Initial Configuration

### Setting the Lobby
The first thing you should do is set the global lobby. This is where players will be teleported after a match ends or when they leave a queue.

1. Go to the location where you want players to spawn.
2. Run the command:
   ```bash
   /1v1 lobby set
   ```
   *Permission:* `ultrapvp.admin.lobby`

### Verifying Installation
Run the version command to ensure everything is loaded correctly:
```bash
/upvp version
```

## Updating
To update the plugin:
1. Replace the old `.jar` with the new one.
2. Restart the server.
3. **Note:** Check the changelogs. If `config.yml` has changed significantly, you might need to regenerate it or add missing keys manually.
