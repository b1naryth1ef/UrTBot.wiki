# API Methods    
    
## Q3API() Class (q3api.py)
The Q3API class provides a basic interface to the Urban Terror server. You should use this for most RCON calls, as some actions are hooked by the bot to help manage functionality (for instance, we keep track of server demos internally).

#### Variables
- `obj.B`: a reference to the BOT() class
- `obj.Q`: a reference to the RCON() class
- `obj.R`: a function reference to the RCON().rcon function

#### Functions
To note, all references of player below suggest either a CID or Player object.    

- `say(msg)`: Says msg to the entire server
- `tell(plyr, msg)`: Privately displays msg to plyr  
- `force(plyr, team)`: Forces plyr to team (obj/str/int)
- `kick(plyr, reason)`: Kicks plyr with a reason
- `smite(plyr)`: Smites (kills) plyr
- `startServerDemo(plyr, allplyr=False)`: Starts a server demo for plyr, or if allplyr is true, starts a server demo for all the players on the server
- `stopServerDemo(plyr, allplyr=False)`: Same as `startServerDemo` except it stops the demos
- `getObj(txt, reply=None)`: Attemps to find a player by some input (user usually) and `if reply`, calls it with error messages.
- `getAdminList()`: Get a list of clients with the 'leetlevel'

## API() Class (api.py)
The API class provides an exstensive interface for controlling plugins, events, listeners and commands. Its the basis of our API between the bot and plugins.

#### Variables
- `obj.plugins`: a dictionary of plugins `name:object`
- `obj.commands`: a dictionary of commands `command:dict`
- `obj.aliases`: a dictionary of aliases `alias:command`
- `obj.events`: a dictionary of events `event:object`
- `obj.listeners`: a dictionary of categories and events
- `obj.booted`: a bool determining whether the bot has loaded everything yet (for buffering of listeners)
- `obj.B`: a reference to the BOT() class
- `obj.Q3`: a reference to the Q3API() class
- `obj.config`: a reference to the global config object

#### Functions
- `addModule(name, obj)`: Add a module named `name`, with object `obj`
- `addCommand(cmd, func, desc='', usage='', level=0, alias=[])`: Add a command with function `func` and details desc, usage, level and alias.
- `rmvCommand(cmd)`: Remove a command
- `addEvent(name, obj)`: Add an event with name `name` and object `obj`
- `addListener(name, func, b_c=None, b_u=None)`: Add a listener with name `name`, function `func`. b_c and b_u are references to bind cid and bind uid. If either is set to an int, the listener will only fire if the client inside the event data matches the bind. You can safely set both.
- `fireEvent(name, data={}, obj=None)`: Fire an event with name `name`, data `data`. If obj is not none, we assume that obj is an Event() object.