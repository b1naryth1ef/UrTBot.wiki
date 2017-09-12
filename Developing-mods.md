# Developing Mods
If your a novice, or a professional programmer, the UrTBot API provides a smart and clean interface with lots of basic and complex functionality to allow you to build whatever you want! All thats required to have a running mod is one Python file inside the bot/mods/ directory. UrTBot was built to be respective to the unique and seperate coding styles of individuals, allowing for lots of leg room in how you design your mod. UrTBot even gives you cool functions and classes for managing configs, permissions, and more!    

## Plugin Structure
    
Plugins are simply one Python file, that contain a few imports and basic functions, and are allowed to interact freely with UrTBot. Plugins contain a few main ways they interact with UrTBot, functions, commands, events and listeners.    

### Plugin Functions
For UrTBot to interact with your plugin, it needs some handy functions to call. Inside your plugin, you should have the following 3 major plugins, which when called can do whatever you want (but we have some basic suggestions).    
`onBoot`: This function is called when the bot first loads     all the plugins. Most likely you'll want to load any configs or database tables here. This is guarenteed to only be run ONCE when the bot first starts up, so your safe to run thread calls here too.    
`onEnable`: Although the bot doesnt currently support enabling/de-abling of plugins, its on the roadmap. To remain ready for when we implement this, this function is called on start, and in theory whenever the plugin is enabled. This is guarenteed to only run at start, and then **after** the plugin has been disabled.    
`onDisable`: This function will be run when the plugin is to disable, at this time it's also run when the bot shuts down. You'll probablly want to save configs here.
 

### Plugin Imports
Plugins are loaded after UrTBot is entirely ready. Therefore you can easily import almost anything from the default structure, such as in the example below. It is in theory possible for your plugin to load other plugins, if you do it in the onEnable function, however this method is not recommended, and you should use the built-in events as a control scheme for inter-plugin communication.    

```python
from bot.main import BOT
from bot.debug import log
from bot.api import listener, Event, command, A, Q3
from bot.config_handler import ConfigFile
import bot.database as database
import bot.const as const
```

### Plugin Configs
Included in UrTBot is a custom config handler, that allows any plugin to use a custom config file. All config files are read/wrote in JSON, but your plugin can interface with them as a dictionary/object. The following demonstrates a typical config usage:    
    
```python
from bot.config_handler import ConfigFile

default = {
    "string_value":"Foo Bar",
    "int_value":1,
    "bool_value":True,
    "list_value":[3, 5, 2],
}

config = ConfigFile(os.path.join('./', 'bot', 'mods', 'config', 'PLUGINNAMEconfig.cfg'), default=default_config)
    
print config.string_value #outputs "Foo bar"
```
    
## Command Structure
Commands are the first half of UrTBot's base functionality. They allow your plugin to be controlled and interface with admins/players, are provide a very wide and open method of operation. To add a command, either call `A.addCommand`, or used the recommended decorator `@command`. The following is a basic example of a command.    

```python
@command('test', 'Blah!', '', 1, ['testies'])
def mapCmd(obj):
    m = obj.msg.split(' ', 1)
    if len(m) == 2:
       obj.client.tell(obj.msg)
    else:
        obj.usage()
```

### Command Objects
When your function is called, UrTBot will pass in an `FiredCommand` object, with a few cool attributes.    
**Dict/Obj access**: Access attributes like a dictionary `obj['example']` or an object `obj.example`    
**Auto-Usage**: Automatically send the command sender a usage message.    
**User/Client**: If requires a client on input, both add `{user}` into the usage statement in place of a generic example, and call Q3.getObj() with A. your user name/slot/etc and optionally B. your `obj.client` which will send a generic message to them, if the query fails.    

## Event Structure
Events are the second major basis of UrTBot. They allow both your plugin to interact with global UrT events, and other plugins. Events are separated into two parts, the `Event` and the `Listener`.   
**Events**       
Events are individual, none-duplicate named, containers that will "fire" when that event happens. They send data to listeners, which can then act on that data, separately from the event and its handler. To register an event, create a new `A.Event` object. To fire that event, simply call `myObj.fire(mydata)` where mydata is a dictionary (or similarly operable data structure) with any data your listeners might need. To see what events are avalible to use, and what information they'll pass on to your listener, see [[Events]]    
**Listeners**
Listeners are functions/classes/etc that want to know when an event, action or thing happens. They are directly tied to individual events, and are called whenever that event goes off. More than one listener may "listen" onto an event, and all will get called when the event is fired. To listen onto an event, use `A.addListener` or the preferred method of using the built-in decorator, `@listener`.
    
### Categories
Events are allowed to use categories to help plugins organize calls. Categories are separated inside an events namespace, by `_`'s. For example, `PLUGIN_TEST_EVENT` has ONE event, and TWO categories, namely 'EVENT' as the event, and 'PLUGIN'/'PLUGIN_TEST' as the categories. Another event may be called `PLUGIN_TEST_EVENTB`, and a listener hooked into PLUGIN or PLUGIN_TEST will get calls from BOTH events.

## Namespaces
UrTBot has a few classifications we make that are important to remember. First of all we have 3 major API objects that your plugin may choose to interact with.    
`BOT` or `B`: This is the main bot, it holds valuable config options, and allows for control over other methods.    
`Q3`: This is your plugins interface to the game server, it wraps around handy rcon functions, and allows direct rcon access with `Q3.R()`.    
`A`: This is the API function, which handles the interface between plugins and the core bot. This allows you to register/unregister commands, events, etc.
    
UrTBot also holds namespaces for two different date storage structures of players, `Client` and `User`. The client, is an interface between a CURRENT in-game player, which allows for various functions `.tell()`, `.kick()` etc. The user on the other hand, is a interface between the database storage object of an in-game OR offline player, and certain long-term storage options `level` etc.
    
## Example

```python
from bot.main import BOT
from bot.api import listener, Event, command, A
from bot.debug import log

my_event = Event('PLUGIN_MYPLUGINNAME_MYEVENTNAME')

@listener(my_event)
def testingEvent(obj):
    log.debug('Testing event works!')

@listener('PLUGIN_TESTPLUGIN_A')
def testListener(obj): pass

@listener('CLIENT_CONN_KICKED')
def testListener2(obj): pass

@command('testing')
def testingCommand(obj):
    obj.client.tell('It works!')
    
def init(B, A): pass
def run(): pass
```