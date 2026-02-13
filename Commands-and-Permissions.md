# Commands & Permissions

Here is the complete list of commands and their associated permissions.

## Player Commands
These commands are available to all players by default (unless restricted).

| Command | Aliases | Description | Permission Node | Default |
| :--- | :--- | :--- | :--- | :--- |
| `/1v1` | `pvp`, `duel` | Opens the main Ultra PvP Menu. | `ultrapvp.use` | True |
| `/1v1 invite <player>` | | Invite a specific player to a duel. | `ultrapvp.invite` | True |
| `/1v1 inviteaccept` | | Accept a pending duel invitation. | `ultrapvp.use` | True |
| `/1v1 invitedecline` | | Decline a pending duel invitation. | `ultrapvp.use` | True |
| `/1v1 forfeit` | `ff`, `surrender` | Surrender during an active match. | `ultrapvp.forfeit` | True |

## Admin Commands
These commands are for server administrators to manage the plugin.

### General Management
| Command | Description | Permission Node |
| :--- | :--- | :--- |
| `/upvp reload` | Reloads all configuration files. | `ultrapvp.admin.reload` |
| `/upvp version` | Displays plugin details. | `ultrapvp.admin` |
| `/upvp menu` | Opens the Admin GUI panel. | `ultrapvp.admin.menu` |

### Arena Management
**Base Permission:** `ultrapvp.admin.arena`

| Command | Description |
| :--- | :--- |
| `/1v1 createarena <name>` | Creates a new arena. |
| `/1v1 renamearena <old> <new>` | Renames an existing arena. |
| `/1v1 deletearena <name>` | Deletes an arena permanently. |
| `/1v1 arena <name> define` | Gives you the wand to select corners. Invokes the setup wizard. |
| `/1v1 arena <name> define pos1` | Sets Corner 1 at your feet (requires active session). |
| `/1v1 arena <name> define pos2` | Sets Corner 2 at your feet (requires active session). |
| `/1v1 verify` | Confirms the arena region and saves the schematic. |
| `/1v1 arena <name> setspawn1` | Sets the start point for Player 1. |
| `/1v1 arena <name> setspawn2` | Sets the start point for Player 2. |
| `/1v1 arena <name> seticon` | Sets the arena's icon to the item in your hand. |

### Kit Management
**Base Permission:** `ultrapvp.admin.kit`

| Command | Description |
| :--- | :--- |
| `/1v1 createkit <name>` | Creates a new kit. |
| `/1v1 renamekit <old> <new>` | Renames a kit. |
| `/1v1 deletekit <name>` | Deletes a kit permanently. |
| `/1v1 kit <name> set` | Updates the kit's contents to your current inventory. |
| `/1v1 kit <name> seticon` | Sets the kit's icon to the item in your hand. |
| `/1v1 kit <name> give` | Gives you the kit contents (for testing/editing). |

### Lobby Management
**Base Permission:** `ultrapvp.admin.lobby`

| Command | Description |
| :--- | :--- |
| `/1v1 lobby set` | Sets the global lobby spawn point. |
| `/1v1 lobby tp` | Teleports you to the set lobby. |

## Permission Groups
For easier setup, you can use these wildcard permissions:

- **`ultrapvp.admin`**: Grants access to ALL admin commands.
- **`ultrapvp.admin.arena`**: Full access to arena commands.
- **`ultrapvp.admin.kit`**: Full access to kit commands.
