This page will go through how to update the bot. If you have not downloaded the bot, then go to https://github.com/Nicklason/tf2-automatic/wiki/Installation.

# Updating the bot

Open the command prompt or a terminal and navigate to the tf2-automatic folder. Enter `git pull` and hit enter. After the changes has been pulled, you then need to run the `npm install` command to update the dependencies that the bot uses.

After pulling the changes and installing the dependencies, then restart the bot. You do this by closing the command prompt / terminal the bot is running in, and then start the bot again by opening a new command prompt / terminal, navigating to the bot, and using `npm start`.

If you're running the bot using PM2, then you need to restart the bot through PM2. Simply restart the bot using the command `pm2 restart <name of process>`. The name of the process should be tf2-automatic. For more help with PM2, please go to the [PM2 wiki](https://github.com/Nicklason/tf2-automatic/wiki/PM2).

## Possible errors

### Unstaged changes

You have unstashed changes, meaning that you have modified a file in the repository. To get rid of these changes, use `git reset HEAD --hard`. Please note that this will delete all changes, if you have code you wish to keep, create a fork / copy of the repository on GitHub and commit your changes to it.

**(Create guide for forking repository)**