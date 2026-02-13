# FAQ & Troubleshooting

## Common Issues

### "My Arena is not showing up in the menu!"
**Solution:** An arena must be "Ready" to appear. Check these 3 things:
1. Did you set **Spawn 1**? (`/1v1 arena <name> setspawn1`)
2. Did you set **Spawn 2**? (`/1v1 arena <name> setspawn2`)
3. Did you **Verify** the region? (`/1v1 verify` after selecting corners)

### "The Arena doesn't reset after a match!"
**Solution:**
- The plugin uses the saved schematic to reset.
- Run `/1v1 verify` again to re-save the schematic.
- Ensure **WorldEdit** is installed and working.

### "Players can't open the menu."
**Solution:**
- Check permissions. They need `ultrapvp.use`.
- Check if they are in a restricted world (if you configured per-world settings, though currently the plugin is global).

### "I get an error 'An internal error occurred' in chat."
**Solution:**
- Check the server console.
- If you see a "NullPointerException", check if your config files are valid valid YAML (no tab characters, correct indentation).
- If you updated the plugin, try regenerating the `config.yml`.

## Need More Help?
If you're still having trouble, please contact support or check the console logs for specific error messages (enable `debug: true` in config.yml).
