# About UrTBot
UrTBot is a server administration bot for [Urban Terror](http://urbanterror.info), which gives admins the power to easily manage and administrate their servers from within the game. It allows players access to strong and informative statistics about their game, while giving powerful options to manage the flow of a game. UrTBot was built mostly as a plugin API for developers who want to extend and enhance its default feature set. It was built as a replacement for the awesome but bulky [B3 Bot](http://bigbrotherbot.net). As opposed to B3, it provides a fast, lightweight, simple yet powerful backend staying simple to use for novices, but allowing strong management for powerusers.

## Advantages over B3
* Intelligent and Fast RCON (Allowing faster response times)
* Easy yet powerful (Full access to all of UrT's commands)
* Light-weight with few dependencies (Easier to install!)
* Built for multiple servers, with support for multiple config files.
* Extremly powerful API (You can do *almost* anything you want!)
* More database options! (Choose from Mysql, Sqlite or Postgres)
* Built around the UrT 4.2, with support for newer commands and the auth system!

## How it works
Instead of waisting costly disk io or network bandwith, UrTBot can wrap around your server providing a clean, fast and smart system for reading Urban Terror output. You simple start the server up using our wrapper, and then start the bot itself up and your ready to go!


## Installation
Although we're currently in our beta stages, your welcome to test and give us feedback on the bot (although production use is currently recommended!). We cant assure you that we wont break things in the future, but we'll try to keep the bot as backwards compatible and easy to upgrade as possible!
    
To install, make sure you have Python and our dependencies (Peewee, dateutil). If you do, just clone the repository (or download one of the zip/tar files from the [downloads section](https://github.com/b1naryth1ef/UrTBot/downloads)), then:    
1. Run `python start.py` to create a new, blank config file and edit it as you please (pay attention to the botConfig section which contains important rcon details) (read up on [[Configs]])!   
2. Start the server in a console with the command `python wrapper.py`, this will start the stand-alone server.    
3. In a new console window, run the command `python start.py`, this will start the bot.    
4. Enjoy! Please report bugs to the [issues](https://github.com/b1naryth1ef/UrTBot/issues) section!   
    
## Developing Mods
UrTBot has an awesome API that allows developers to interface and control the game server however they want. We'd love for you to start making mods, and even though the Mod API is subject to change in future versions, we encourage users to jump right in and have fun. Checkout: [[Developing Mods]] for more on developing your own kickass plugins/mods!    
    
## Credits
I owe a lot of credit to a lot of people, and I'm sure I'll miss someone here so I'm sorry in advance. For now, cue cheesy music. First and foremost is the awesome Neek (aka [spekode](http://github.com/spekode). He's helped a lot along the way, and wrote some of the coolest portions of codes. Even if he ditched me to go sit in a corner ;). Next up is Wolf for being a kickass tester and friend along the way. Respect goes to all the members of [`SoC](http://soc.hydr0.com) for testing, supporting, using, and breaking the bot. Cheers to all the devs of B3 bot, we've based a lot of the bot off of they're awesome foundations. Finally credits to UrTDevs and the haters!