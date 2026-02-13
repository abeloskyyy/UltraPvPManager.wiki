# Configuration

## config.yml
The main configuration file handles global settings.

```yaml
settings:
  min-name-length: 1
  max-name-length: 24
  invite-timeout: 60      # Seconds before an invite expires
  debug: false            # Enable for console logs if you have issues

lobby:
  world: world            # Set these using /1v1 lobby set
  x: 0.0
  y: 64.0
  z: 0.0
  ...

match:
  countdown:
    duration: 5           # Seconds before fight
    freeze-players: true  # Freeze movement?
    prevent-damage: true  # Prevent hitting during countdown?
  
  end:
    spectator-duration: 3 # How long loser sees the winner before TP
    teleport-delay: 3     # Delay before sending to lobby

worldguard:
  enable: true
  temporary-pvp-override: true # Force PvP allow in region during match
```

### Sounds
You can customize every sound effect in the `sounds` section. Use [Spigot Sound Names](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html).

### GUI Menus
The `gui` section allows you to edit the specialized menus.
- **Slots:** Start at 0 (top-left).
- **Materials:** Block names (e.g., `DIAMOND_SWORD`).
- **Lore:** Supports color codes using `&`.

## messages.yml
This file contains all the text displayed to players. You can translate the plugin entirely or change the color scheme.
- Supports standard Minecraft color codes (`&a`, `&c`, etc.).
- Use `{placeholder}` tags where available (e.g., `{player}`, `{arena}`).
