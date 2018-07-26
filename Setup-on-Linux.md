This guide will go through how to set up your **tf2-automatic** bot up on a VPS to run 24/7.

# Getting a VPS
I recommend using Digitalocean, as it is very easy to set up a VPS. If you haven't made an account already, then you can sign up with [this link](https://m.do.co/c/25781921f304) and get $10 to work with. It is enough to have it for two months, if you want to run it for longer, then you'll need to pay for it.

Once you have created your account, go to https://cloud.digitalocean.com/droplets/new and create a droplet. Choose Ubuntu 16.04 or 18.04, and select the $5 plan, it is more than enough to run a single bot with, if not multiple. Choose a region that suits you, maybe enable monitoring if you want to see graphs of your usage. Once you have everything configured, proceed to click on "Create".

Once you have created the droplet you will receive an email sent to the address you signed up with. This contains the IP, username and password, you will use this in the next step.

# Connecting
You want to have a client to connect to your server with. Go to https://www.putty.org/ and download the 32-bit or 64-bit msi installation file.

Once it is downloaded, run the file, it will install putty. Once the download has finished, open Putty. This is where you will use the mail that has been sent to you. In the hostname box, paste in the IP, then add a name in the box below, and click on save. This will save your session so you can easily connect to your VPS later on.

To connect to the VPS, double-click on the session.

If it is your first time connecting to the server, it will ask you to login with the username and password received in the mail. Type `root` when asked for the username, and hit enter. You will now be asked for the password, copy the password from the mail, and rightclick in putty to paste it. You will not see the password as it is hidden. Hit enter. You will now be asked to create a new password, you will be using this password from now on when you connect to the server (you can always change it later with `passwd`).

You're now connected.

# Downloading NodeJS
We'll download the newest version of NodeJS. Copy the block below and paste it into putty.
```
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Once you have used both commands, run the following command
```
sudo apt-get install -y build-essential
```

This will take a few minutes to do.

(from https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)

Once your done installing, you're now ready to download the bot.

# Downloading the source
You're VPS will already have `git` installed. Write `git clone https://github.com/Nicklason/tf2-automatic.git` to install the repository.

Once it is done installing (should only take a few seconds), then it is really just the same as configuring the bot on your PC. In the terminal, type `cd tf2-automatic`.

This will navigate to the bot.

Install the modules by writing `npm install`, it will take a few seconds to install the modules. Remember to follow the [phantom installation guide](https://github.com/Nicklason/tf2-automatic/wiki/Setup-on-Linux#phantomjs-installation) when you are done.

# Uploading files
Now you want to upload the `temp` folder to the VPS. We'll do that using FileZilla.

Download FileZilla [here](https://filezilla-project.org/). Once installed, we want to do something similar to the putty setup. Click on `File` in the top left corner, and then click on `Site Manager`. Add a new site by clicking on `New Site`. Give it the same name as you did in putty (or something else, I don't care). Choose the SFTP protocol and add the IP to the host field, the default port for SSH is port 22. Use whatever logon type that you like, and click on `OK` when you are done.

We're now ready to connect to the server.

Click on the the button in the top left corner (Open the Site Manager) and click on the site that you added. Then click on `connect`.

You're now connected to the VPS. You can see your own PC's files on the left, and the VPS's files on the right. Find where you have saved your `temp` folder on your own PC, and open the `tf2-automatic` folder on the VPS. Now right-click on the `temp` folder and click on `Upload`. Once uploaded, you're (almost) ready to run the bot. You can now close FileZilla.

# PM2
Just like you can run the bot on your PC using the command `node automatic.js`, you can do that on the VPS aswell. But there is a flaw, you need to have the terminal open to run the bot. This is where `pm2` will help you.

`pm2` will run your bot as a background process, so you don't need to have the terminal open for the bot to work. It will also restart your bot if it crashes. `pm2` can do many cool things, but we'll only be using a few of the many commands and features that it has to offer.

To install `pm2`, write `npm install pm2 -g` in the terminal.

Once installed, make sure that you have stopped the bot if you have it running somewhere else, if you don't, then you'll be in for a treat, not a good treat, it's a bad treat, don't run the bot twice with the same account. Ok? Cool.

Once installed, navigate to the `tf2-automatic` folder if you haven't already, and write `pm2 start automatic.js`. This will start the bot in the background. You can see the bot start by using writing `pm2 monit` (to exit again, press `q`, or `ctrl + c`).

To ensure that the bot will always be on (as long as the VPS is running), write `pm2 startup`. This command will make `pm2` start when your VPS starts, and it will run all saved processes. To save your processes, write `pm2 save`.

Your bot will now run 24/7 and restart when it crashes, all thanks to `pm2`.

To stop the bot again, just write `pm2 stop automatic`.

# PhantomJS installation
PhantomJS is used to take screenshots of the trades that the bot handles. On Linux you need to install some packages for it to work properly.

Write the following commands.
```
sudo apt-get update
sudo apt-get install build-essential chrpath libssl-dev libxft-dev
```

```
sudo apt-get install libfreetype6 libfreetype6-dev
sudo apt-get install libfontconfig1 libfontconfig1-dev
```

Once installed, then you bot will take screenshots of the trades and upload them to the **TF2 Automatic API**.

(from https://gist.github.com/julionc/7476620).