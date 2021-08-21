The config is **the place-to-be**! Here you can change a lot of stuff which you will most likely want to change!

## Adding a price
Yeah that's right. You can choose what price the player can get and how much chance a player has to get a certain price. The latest version supports money & item prices.

The chance is determined by ALL the chances combined and the chance of a single price compared to the combined chance. Pretty hard to explain. Lets say you have 7 prices each having a chance of 20. 7 x 20 is 140. Now each price will have a 20/140 chance of winning. Now if you add let's say an 8th price with a 70 chance. Now the total will be 210. And you'll have a 70/210 chance of winning. You could technically total everything to a 100 and calculate it easier but that's up to you and not necessary! 

Head over to the `Config.lua` file! Here is all the prices which will be used. You can add as many prices as you want. Just make sure the correct preset logic is being followed, order does not matter:
```lua
Common = {
    chance = 20,
    message = '~g~You won a new scratch ticket!~s~ Maybe this time you will win big?',
    price = {
      price_money = 0,
      item = {
        price_is_item = true,
        item_name = 'scratch_ticket',
        item_label = 'Scratch Ticket',
        item_amount = 1
      }
    }
},
```

Note: The last object should NOT have a `,` at the end. 

### Money Price
You want the price to be moneys? Great! Change the `price_is_item` into `false`! It'll ignore whatever is put into the item slots and it will just give you a money price.

NOTE: The default `$` currency is being used for a money price. You can change the currency in the `locales/en.lua` _(by default)_.

### Item Price
You can also win an item or even items, so for example a couple of breads, orrrr even a WEAPON if you really wanted to! The possibilities are endless. It just has to be a valid item. If you can do `/giveitem <player_id> <item>` and the `<item>` is valid you'll probably be also able to give it in a scratch ticket.

All you have to do is make sure that the `price_is_item` is equals to `true` and it'll automatically use the item as a price.

* `item_name` is the name which is given. So which you use in the `/giveitem`. (e.g. "scratch_ticket")
* `item_label` is the label, so what will be shown ON the ticket as price (e.g. "Scratch Ticket")
* `item_amount` is the amount of items you'll receive if you win! (e.g. 3 breads)

NOTE: Current version does not check for weight yet. It'll just give the items anyway as it would be you know a bit harsh if say you won a gun and you could not get it because your inventory is full. Maybe I will add an option to still enable it somehow!