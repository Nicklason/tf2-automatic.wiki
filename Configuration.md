The configuration guide will help you configure your **tf2-automatic** bot.

# Installation
Once you have installed the bot by following the [installation guide](https://github.com/Nicklason/tf2-automatic/wiki/Installation), you need to run the bot once to generate a folder called `temp`, and two files, `config.json` and `account.json`. These two files are the only ones that you should be editing, unless you know what you are doing, you madman. The `temp` folder contains all the information that the bot needs to run. If you download the bot again, simply transfer the `temp` folder to the new bot, and it will continue where it left off, seamlessly.

# Configure the bot
The `account.json` file contains all the information that are unique to the bot account, it includes the `username`, `password`, `shared_secret` (used to generate 2FA codes to sign in with), `identity_secret `(used to accept mobile confirmations), and `bptfToken`.

You can get the secrets from the Steam Desktop Authenticator as explained in the [README](https://github.com/Nicklason/tf2-automatic).

You get the bptfToken by signing onto https://backpack.tf with the account you want to use the bot with, and then get your `access token` from https://backpack.tf/connections. This token is used to manage your listings on the site.

# Config
In the `config.json` file, you want to add your backpack.tf API key (`bptfKey`). Go to [backpack.tf](https://backpack.tf/developer) and click on Manage my API keys. Create one if you don't already have one, use `http://localhost` as the domain. The API key is used to check if a user is banned on the site.

Other thing you want to add is your API access to the **TF2 Automatic API**, you can find it [here](https://tf2automatic.com/manage). The API keeps track of all your prices, and gives you access to the autopricer (if you have a full subscription).

Lastly you should add your own steamid64 to the `owners` list. You need to do that to be recognized by the bot that you are the owner, and you have access to use the commands. You can find your steamid64 by going to a site like [SteamRep](https://steamrep.com) or [Rep.TF](https://rep.tf) and paste in your Steam Profile URL.

You should **NOT** include `<>` in your config, it is meant to show you what to paste in there.

When you have configured the bot, try and run. You do that by double-clicking on the `automatic.bat` file, or by running the bot by writing `node automatic.js` in the cmd / terminal. If the bot goes online and shows as being in-game **tf2-automatic**, then you know that you have done something right.

If you ever decide to update the config, you will need to restart the bot for the changes to take place. See the [installation guide](https://github.com/Nicklason/tf2-automatic/wiki/Installation#updating) on how to update the bot, it explains you how to restart the bot.