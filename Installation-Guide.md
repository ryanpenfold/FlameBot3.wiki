Installation of Flame is roughly the same as the other two versions, however there are some differences. This document outlines how to setup the bot for usage on your computer. It is highly reccommended to use the public release version that is hosted by me - Ryan Penfold. You can invite it using the link below.

**Invite To Be Added**...

# Installing Flame 3 Locally
## Prerequisites
You will need to begin setting up:
* [The Latest LTS Version of Node.js](https://nodejs.org)
* [Git](https://git-scm.com/)
* Discord.js

## Installation
Install Git and Node.js using the links above.

To download Flame 3 - please use ``git clone https://github.com/ryanpenfold/FlameBot3/`` in a directory you will be able to access.

Once it's been downloaded, perform ``cd FlameBot3``, and then run ``npm install discord.js`` to install the Discord.JS client.

## Setting up for First-Time Run
Once Discord.js has installed, go to the [Discord Developer Portal](https://discord.com/developers/), click on the Applications tab, and click the 'New Application' button, giving it a name.

Once your done, click on the new application you just created, and click on the Bot button. It should generate a token for you to copy into the config file, and invite it to your server.

Rename the ``config.default`` file to ``config.json``, and open it in your text/code editor of choice, and replace the text in the token area that is marked with the bot token.

Right click on the Bot User with Discord Developer Tools enabled, and click on 'Copy User Id', and paste it in the clientId section, and do the same for guildId. Save the config file.

## Updating Commands and Running
After setting it up for first time run, run ``node deploy-commands.js`` command in a terminal/commandline, then run ``node main.js``.

It should be live once it is setup.