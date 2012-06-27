# About
UrTBot is a wrapper around [Urban Terror](http://urbanterror.info) which allows admins to easier administrate, control and limit their server through builtin plugins, an a greatly extendable plugin API. It was inspired off the cool [B3 Bot](http://bigbrotherbot.net) which is avalible to use for lots of games. As opposed to B3, our goal is to remain fast, lightweight, simple and easy to use, while staying reliable and useable for power-admins.

##Advantages over B3
* Smarter/Faster RCON (Meaning faster commands!)
* Easier (but still 100% configurable!)
* Light-weight (Less LOC means less fail!)
* Multi-config (No need to install multiple times just to run it on different servers!)
* Powerfull API (Meaning you can do anything!)
* More database options! (Mysql, Sqlite, Postgres)
* Less buggy! (We've learned from others mistakes)
* Supports modded ioq3 servers! (for extra features)

##Installation
Although we're currently in our beta stages, your welcome to test and give us feedback on the bot (although production use is currently recommended!). We cant assure you that we wont break things in the future, but we'll try to keep the bot as backwards compatible and easy to upgrade as possible!
    
To install, make sure you have Python and our dependencies (Peewee, dateutil). If you do, just clone the repository (or download one of the zip/tar files from the [downloads section](https://github.com/b1naryth1ef/UrTBot/downloads)), then:
1. Run `python start.py` to create a new, blank config file and edit it as you please (pay attention to the botConfig section which contains important rcon details) (read up on [[Configs]])!   
2. Start the server in a console with the command `python wrapper.py`, this will start the stand-alone server.    
3. In a new console window, run the command `python start.py`, this will start the bot.    
4. Enjoy! Please report bugs to the [issues](https://github.com/b1naryth1ef/UrTBot/issues) section!   

##Developing Mods
UrTBot has a kickass API that allows developers to mess around with the internals, and (hopefully) break stuff along the way. We'd love for you to start making mods, and even though the Mod API may change in the future, we encourage users to jump right in and have fun. Checkout: [[Developing Mods]] for more on developing your own kickass plugins/mods!    
    
##Credits
I owe a lot of credit to a lot of people, and I'm sure I'll miss someone here so I'm sorry in advance. For now, cue cheesy music. First and foremost is the awesome Neek (aka [spekode](http://github.com/spekode). He's helped a lot along the way, and wrote some of the coolest portions of codes. Even if he ditched me to go sit in a corner ;). Next up is Wolf for being a kickass tester and friend along the way. Respect goes to all the members of [`SoC](http://soc.hydr0.com) for testing, supporting, using, and breaking the bot. Cheers to all the devs of B3 bot, we've based a lot of the bot off of they're awesome foundations. Finally credits to UrTDevs and the haters!