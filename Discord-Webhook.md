Discord's built in Webhooks function as an easy way to get automated messages and data updates sent to a text channel in your server.

# Adding a webhook
### Discord
1. Head over to your Discord Server
2. Create a channel where you want your messages to be send in. You can ofcourse choose the visibility settings yourself. Only FiveM names and identifiers will be shared. 
3. Open your server settings
4. Head over to "Integrations"
5. Create webhook
6. Give it a name and image and make sure to assign it to the created channel (see step 2)
7. Press on "Copy Webhook URL" and you're all set for the Discord part

### Code
1. Now open up the `dr-scratching` folder and head over to `server/s_webhooks.lua`
2. On line 1 you should paste in your webhook URL, so something like this: `local webhook <const> = "https://discord.com/api/webhooks/921870539553931274/m98gUl90KFtcu4a6pgAh05WGs6Y79S"`
3. On "possible cheating attempts" you can also receive a notification. If you want this, put the role ID in line 2
4. Now head over to `config.lua` in the root folder and edit the `Config.Webhooks` to your likings. Make sure `webhooksEnabled` is set to `true`

```lua
Config.Webhooks = {
  webhooksEnabled = true, -- enable/disable webhooks. Place your 'Discord WEBHOOK URL' in server/s_webhooks.lua:1
  logProperties = {
    possibleCheatingAttempt = true, -- will trigger on possible cheating attempt
    winMessages = true, -- will trigger on win (both money and item)
    loseMessages = false, -- will trigger on lose
  },
}
```

Goodluck!