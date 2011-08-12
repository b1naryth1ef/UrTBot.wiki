#Events:    
_Anything with a "+" is added in._    
+kill     
	-Attacker : str    
	-Victim : str    
	-Method : str    
death    
suicide    
tk    
    
pickup flag    
drop flag    
cap flag    
return flag    
    
plant bomb    
defuse bomb    
drop bomb    
pickup bomb    
bomb explode    
    
round over    
red win    
blue win    
round tie    
    
+msg    
	-Sender : str    
	-Message : str    
	-IsCommand : Bool    
cmd    
+conn    
	- Uid : str (possibly int later on, so be ready for that (Just Str() everything))    
	- Name : str    
	- IP : str    
    
#API Hooks:    
Register(Type, Data) - Type is either command or event. Data is tuple of (command/event name, function)    
ping() - Tests if a plugin is working / API is functioning    
say(msg) - Posts a MSG into chat w/ correct formatting/coloring    
tell(uid,msg) - Tells a user something (UID should be int?)    
rcon(cmd) - Returns the output of a RCON command    
plist() - Proper list of connected players (They're all objects!)    
q(cmd) - Access to PyQuake3 (Just don't use this!) 