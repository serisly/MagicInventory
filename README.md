# Magic Inventory

Personal FFXIV plugin (Dalamud API 15) I made to cut down on bag and retainer cleanup. Everything works inside the game's own windows and stops if you move or close them.

## Install
1. Open `/xlsettings` -> **Experimental**.
2. Add this URL under **Custom Plugin Repositories**:
   ```
   https://raw.githubusercontent.com/serisly/MagicInventory/main/repo.json
   ```
3. Save, open `/xlplugins`, and install **Magic Inventory**.

## Features
Type `/m` to pick a sell preset (**Safe**, **Balanced**, or **Clear Space**) and adjust thresholds. Right-click any item in your bags or retainers to pin a custom rule for it.

When sorting retainers, Magic Inventory deposits bag items into matching retainers and pulls materials you need for tracked recipes.

When selling, it sells junk to vendors, turns in outgeared drops for GC Seals, and checks Universalis sale history before preparing Market Board listings. Review mode stays on by default so you check the price before confirming, and stale or dead listings show a prompt next to your active listings.

Magic Inventory also moves eligible gear into your Armoire or Glamour Dresser and extracts materia once an item reaches 100% spiritbond. Inside your inventory, it adds a `Use All` button for untradable and unowned unlockables or MGP cards.

You can track recipes with `/m track` or the Crafting Log. From the tracker overlay, you can start Quick Synthesis and buy missing mats one click at a time at a Market Board.

## Commands
- `/m` or `/magic`: open the settings window and item browser.
- `/m sort`: sort your bags and retainers, or extract materia from gear.
- `/m sell`: sell items at a vendor, Grand Company, or Summoning Bell.
- `/m buy`: buy tracked recipe mats at a Market Board.
- `/m track <recipe> [qty]`: track a recipe (e.g. `/m track fish soup 5`, `/m track clear`).
- `/m use`: use untradable, unowned unlockables and MGP cards.
- `/m scan`: refresh Home World Market Board prices.
- `/m stop`: stop whatever is running.
