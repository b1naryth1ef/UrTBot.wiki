#API Methods    
    
##API() Class        
- Color support: `API.x` (RED, GREEN, YELLOW, BLUE, CYAN, MAGENTA, WHITE, BLACK)    
- Direct bot support `API.B.x` (Please, dont use this!)    
- Direct RCON support `API.Q.x` (Not recommended to use this!)
- `tester()`: prints out a test message.    
- `say(message)`: Use this to print out global messages.        
- `tell(clientID, message)`: Use this to tell people stuff.    
- `rcon(command)`: Preferred way to directly use RCON with the server.    
- `getPlayer(playerid)`: Get the player object (**Not Implemented**)    
- `getPlayers()`: Return a list of all player objects (**Not Implemented**)     
- `getCommands()`: Return a dict of registered commands/functions.     
- `whatTeam()`: Take a team integer, and return red, blue, spec or zombie.  
- 'getCmd(command)`: Get the command info.      

###The Big Ones
- `addListener(event, function)`: Add a listener.     
- `addListeners(events, function)`: Add multiple listeners (Events is a list).    
- `addCmd(command, function, description, level)`: Add a command.
- `addCmds(commands)`: All of the above, except in a tuple/list inside a list `[(a,b,c,d),(w,x,y,z)]`.    
- 'addTrigger(trigger)`: Add an 'event' which can be called.    