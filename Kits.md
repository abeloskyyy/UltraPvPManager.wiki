# Kit Management

Kits determine the equipment (armor, weapons, potions) players will have during a duel.

## Creating a Kit

1. **Create the Kit:**
   Run the command:
   ```bash
   /1v1 createkit <KitName>
   ```
   *Example: `/1v1 createkit PvPCrystal`*

2. **Prepare your Inventory:**
   Arrange your inventory exactly how you want the player to receive it.
   - Put armor in the armor slots.
   - Put items in the hotbar and main inventory.
   - Offhand items are supported.

3. **Set the Icon:**
   Hold the item you want to represent the kit in the menu and run:
   ```bash
   /1v1 kit <KitName> seticon
   ```

## Editing a Kit

If you want to change the items in a kit:
1. **Get the current kit** (optional, if you want to start from the existing one):
   ```bash
   /1v1 kit <KitName> get
   ```
2. **Modify your inventory.**
3. **Update the kit:**
   ```bash
   /1v1 kit <KitName> set
   ```
   This overwrites the kit with your current inventory.

## Deleting a Kit
To remove a kit permanently:
```bash
/1v1 deletekit <KitName>
```
