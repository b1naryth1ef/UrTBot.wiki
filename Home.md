# About
UrTBot is a wrapper around [Urban Terror](http://urbanterror.info) which allows admins to easier administrate and control a server through builtin and extendable plugins. It was inspired off the cool [B3 Bot](http://bigbrotherbot.net) and main aim is to be a fast, smart, and simple solution to otherwise lengthy and complex adminstrative actions.

##Advantages over B3
* Faster, and safer RCON (No delay in sending commands yet 100% thread-safe!)
* Smaller (Less code is cooler!)
* Easier (Config it to your hearts delay, or boot it pretty much out of the box!)
* More Active (Because shit just needs to work!)
* Simpler dependencies (All the options!)
* Awesome API (Because awesome is just awesome!)

##Installation
Although we're currently in a semi-beta stage, your welcome to test and give us feedback on the bot (and we've even spotted it used in production a few places!). We cant assure you that we wont break things in the future, but we'll try to keep the bot as backwards compatible and easy to upgrade as possible!
    
To install, make sure you have Python. If you do, just clone the repository (or download one of the zip/tar files from the [downloads section](https://github.com/b1naryth1ef/UrTBot/downloads)), then:
1. Run `python start.py` to create a new, blank config file and edit it as you please (pay attention to the botConfig section which contains important rcon details) (read up on [[Configs]])!   
2. Start the server in a console with the command `python wrapper.py`, this will start the stand-alone server.    
3. In a new console window, run the command `python start.py`, this will start the bot.    
4. Enjoy! Please report bugs to the [issues](https://github.com/b1naryth1ef/UrTBot/issues) section!   

##Developing Mods
UrTBot has a kickass API that allows developers to mess around with the internals, and (hopefully) break stuff along the way. We'd love for you to start making mods, and even though the Mod API may change in the future, we encourage users to jump right in and have fun. Checkout: [[Developing Mods]] for more on developing your own kickass plugins/mods!    
    
##Credits
I owe a lot of credit to a lot of people, and I'm sure I'll miss someone here so I'm sorry in advance. For now, cue cheesy music. First and foremost is the awesome Neek (aka [spekode](http://github.com/spekode). He's helped a lot along the way, and wrote some of the coolest portions of codes. Even if he ditched me to go sit in a corner ;). Next up is Wolf for being a kickass tester and friend along the way. Respect goes to all the members of [`SoC](http://soc.hydr0.com) for testing, supporting, using, and breaking the bot. Cheers to all the devs of B3 bot, we've based a lot of the bot off of they're awesome foundations. Finally credits to UrTDevs and the haters!