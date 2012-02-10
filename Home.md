Welcome to the home of UrTBot, a threaded, small, fast bot for Urban Terror!     
    
## About
UrTBot was made by two uber-nerds who love Urban Terror, but dont extend the same love to Big Brother Bot. Although they appreciate the code, they felt they could do better. And thus UrTBot was born. It's a Python based bot thats meant to be used as an alternative to B3, which is a little bulkier (being built for more then UrT)

##Advantages over B3
* Threaded (With lots of settings!)
* Faster, safer RCON (No delay in sending commands!)
* Smaller (Less code is cooler!)
* Easier (Lots of settings, or none at all!)
* More actively developed (Updated often!)
* (Almost) Dependency Free (Except for Python and Buzhug (A database))

##Installation
UrTBot is currently in an open beta (being open-source). We dont recommend using the bot for high-activity servers, or on a large production scale. We can't assure you that we won't be breaking the database in the future, however we pledge to keep future updates as compatible as possible. 
    
To install, make sure you have python. If you do, just clone the repository (or download one of the zip/tar files from the [downloads section](https://github.com/b1naryth1ef/UrTBot/downloads)), then:
1. Move config_sample.py to config.py, and edit it with your favorite text-editor. Make sure to keep everything python-compatible in there (if you don't know how to do this, just don't change anything to majorly    
2. Start the server in a console with the command `python wrapper.py`, this will start the stand-alone server.    
3. In a new console window, run the command `python start.py`, this will start the bot.    
4. Enjoy! Please report bugs to the [issues](https://github.com/b1naryth1ef/UrTBot/issues) section!   

##Developing Mods
Although the Mod API may change in the future, we'd love for you to start making your own module to complement UrTBot. Checkout: [[Developing Mods]] for more on Mods!