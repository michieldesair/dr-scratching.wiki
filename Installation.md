### How to install dr-resources?

_If you want to make a installation guide which can be displayed in here? Let me know!_

**ESX Framework is required**. v1-final should definately work, I have not tested any other versions, it might work though? If you want to change the language you may change the source code to however you'd like it to be!

1. Download the latest dr-scratching version [here](https://github.com/xDreamLand/dr-scratching/releases/)
2. Extract into your resources/ folder (you can put it in subfolders if you want)
3. run the `.sql` file, this will add scratch_ticket as an item in your database.
4. All set, check the console for errors, if none try it out in-game: `/giveitem [your_playerid] scratch_ticket 1`, you can now add it into your shop or do whatever you want with it. You just have to give the item to the player. Read [this](https://esx-framework.github.io/es_extended/server/xplayer/functions/addinventoryitem/) (ESX Documentation: xPlayer.addInventoryItem) for more information.

### Using esx_inventoryhud?
Using esx_inventoryhud you'll experience issues with the UI not dissapearing. Nothing I can personally do to deal with that _(I think)_. There is a fix though! Go to `esx_inventoryhud/config.lua` and add `scratch_ticket` to the `Config.CloseUiItems`
