# Staff Menu Guide

The Staff Menu is a powerful GUI that allows administrators to manage every aspect of the Ultra PvP Manager plugin without typing complex commands.

## Accessing the Menu
- **Command:** `/1v1 adminmenu`
- **Permission:** `ultrapvp.admin.menu` (or `ultrapvp.admin`)

## Main Menu Overview
When you open the menu, you will see three main sections:
1. **Arenas (Diamond Sword):** Opens the Arena Manager.
2. **Kits (Chest):** Opens the Kit Manager.
3. **Set Lobby (Beacon):** Starts the wizard to set the global lobby location.

> **Note:** The Arena and Kit buttons will be **LOCKED** (Red Glass) until you have set the Lobby location at least once.

---

## Arena Manager
This menu lists all existing arenas with their status.

### Status Indicators
Each arena icon shows:
- **Status:** ready (Green) or Not Ready (Red).
- **Visibility:** Visible (Green) or Hidden (Gray).
- **ID:** The internal ID of the arena.

### Controls
- **Left-Click:** Open the **Arena Editor** for that specific arena.
- **Shift-Right-Click:** **Delete** the arena (requires confirmation).
- **Emerald Button:** Create a **New Arena**.

### Arena Editor
Inside an arena's specific menu, you have quick access to tools:
- **Beacon (Define Area):** Gives you the wand or allows you to redefine corners.
- **Blaze Rod (Set Spawns):** Shows current spawn coordinates. Click to update them to your current position.
- **Painting (Set Icon):** Drag and drop an item to change the arena's icon.
- **Name Tag (Rename):** Rename the arena via chat prompt.
- **Lime Dye (Toggle Visibility):** Hide the arena from players without deleting it.

---

## Kit Manager
This menu lists all created kits.

### Controls
- **Left-Click:** Open the **Kit Editor**.
- **Shift-Right-Click:** **Delete** the kit.
- **Emerald Button:** Create a **New Kit**.

### Kit Editor
- **Chest (Set Items):**
  - **Click:** Updates the kit with your *current* inventory contents (armor + items).
  - **Lore:** Shows if items are currently saved or not.
- **Painting (Set Icon):** Change the display icon.
- **Name Tag (Rename):** Rename the kit.
- **Lime Dye (Toggle Visibility):** Enable/Disable the kit in the public menu.

---

## Deletion Confirmation
To prevent accidents, deleting an arena or kit requires a second confirmation step.
- **Green Wool:** Confirm Delete (Irreversible).
- **Red Wool:** Cancel and go back.
