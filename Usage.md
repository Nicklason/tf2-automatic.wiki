This guide will help you understand how the bot works, and how to use the commands that it has to offer.

# Startup
When the bot starts, it removes all listings from www.backpack.tf, and then creates them again with your current pricelist, the pricelist is retrieved from the **TF2 Automatic API**.

The bot updates all listings once every 30 minutes to make sure that they are all up to date with the current pricelist, so you might see it not having any / not many listings compared to what it usually does while it is updating the listings.

# Commands
If you are an owner of the bot, meaning that your `steamid64` is in the `owners` list in the config, then you have access to the owner commands, and can see them all by using the `help` command.

To manage the the items you bank, and their prices, you have the commands `add`, `update`, and `remove`.

The way that the commands are structured, is that you have many different parameters that you can give them, and it has to be written in a specific way.

For example, ff you want to bank Team Captains, then you want to use the `add` command to add the item to your pricelist. It will look like this `!add name=The Team Captain&limit=2`. It will add an The Team Captain to your pricelist, and it will max keep 2 of them.

In the example above, you use the parameters `name` and `limit`, there are many more for the `add` command: `name`, `quality`, `craftable`, `killstreak`, `australium`, `effect`, `autoprice`, `buy_metal`, `buy_keys`, `sell_metal`, `sell_keys` and `limit`.

The way you use the options is by using it with this syntax: `option1=value1&option2=value2...`

If you're using the autopricer, then you don't need to worry about updating the price of the item. You autoprice the item by default, so if you do `!add name=The Team Captain`, it will assume that you are trying to autoprice it.

All options, except for the `name`, has a default value. They are: `quality=Unique`, `craftable=true`, `killstreak=0`, `australium=false`, `effect=null` and `autoprice=true`. If you don't add a limit, it will then use the default limit in your config, the default limit is 1.

Updating works the same way, but you need to write out the exact name of the item you want to update.

If you want to stop banking Team Captains, then do `!remove items=The Team Captain`. It will remove the item from your pricelist and remove all listings that you have for the item on www.backpack.tf.

If your friendslist is full, you can clear it by doing `!removefriends`, this will remove all friends that the bot has.

To use Backpack Expanders, use the `use` command: `!use name=Backpack Expander&amount=1`.

There is no command to donate / buy premium from www.backpack.tf, you need to do this manually.

# Listings
You might have added an item to the pricelist, but it is not listed on the site. There can be many reasons to why it is not there, but the most common one is simply that your bot did make the listing, but it is hidden because it does not have enough metal / keys in its inventory.

Another reason can be that www.backpack.tf has not updated your inventory yet, so a buy or sell order is not made. All you can do here is wait for the inventory to be updated on the site.
