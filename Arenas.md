# Arena Management

Arenas are the core of Ultra PvP Manager. Each arena is a defined region in your world where fights take place.

## Creating an Arena (Step-by-Step)

### 1. Create the Arena
Run the command to register a new arena name:
```bash
/1v1 createarena <ArenaName>
```

### 2. Define the Region
You need to tell the plugin where the arena is located physically.
1. Run `/1v1 arena <ArenaName> define`.
2. You will receive a **Selection Wand**.
3. **Left-Click** a block to set the first corner.
4. **Right-Click** a block to set the second corner.
5. Alternatively, you can stand at the corners and type:
   - `/1v1 arena <ArenaName> define pos1`
   - `/1v1 arena <ArenaName> define pos2`

### 3. Save the Schematic
Once both corners are selected, you must "verify" the arena. This saves the blocks and the entities in the arena as a file, allowing the arena to reset automatically after matches.
```bash
/1v1 verify
```
> **Note:** Any entities (armor stands, mobs) inside the region when you verify will also be saved and restored!

### 4. Set Spawn Points
Go to where you want the players to start.
- Stand at Player 1's spot: `/1v1 arena <ArenaName> setspawn1`
- Stand at Player 2's spot: `/1v1 arena <ArenaName> setspawn2`

### 5. Set an Icon (Optional)
Hold an item in your hand (e.g., Diamond Sword, Grass Block) and run:
```bash
/1v1 arena <ArenaName> seticon
```
This icon will be displayed in the Arena Selection Menu.

## Ready Status
An arena is considered **READY** and will appear in menus only if:
1. It has a verified Region (Schematic saved).
2. Spawn 1 is set.
3. Spawn 2 is set.

## Reset System
Ultra PvP Manager uses a schematic-based reset system.
- When a match starts, the plugin tracks block changes.
- When the match ends, the plugin restores the original state using the saved schematic.
- **Important:** Do not build inside the arena region *after* verifying, or your changes will be undone after the first match. If you edit the map, run `/1v1 verify` again to update the schematic.
