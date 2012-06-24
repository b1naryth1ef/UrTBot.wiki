Developing mods with the UrTBot API is fun, simple, and extremely powerful. All thats required is one .py file inside the bot/mods/ directory, with a function and any imports/commands/listeners/events you want, and UrTBot will handle the basic operation.    

## Plugin Structure
    
Plugins are simply one python file, that contain a few imports and basic functions, and are allowed to interact freely with UrTBot.    

### Plugin Functions
Every plugin is required to contain the run function, which is called (threaded) when the bot is ready for your plugin to run. UrTBot will **NOT** run your plugin if it fails to have this function. Along with the run function, we provide a few other handy functions to help with the control structure of your plugin.    
- `init`: This is a threaded function that should either set some globals (which is somewhat deprecated and may be removed) or load required items. The BOT class and config class are passed into this function. It is not recommended you run database calls in this function, but rather in the run function.    
- `registerLoops`: This is a threaded function that should contain either a loop, or a spawner that threads multiple loops. It's called after init, but before run.    

### Plugin Imports
Plugins are loaded after UrTBot is entirely ready. Therefore you can easily import almost anything from the default structure, such as in the example below. It is in theory possible for your plugin to load other plugins, if you do it in the run() function, however this method is not recommended, and you should use the built-in events as a control scheme.    

```python
from bot.main import BOT
from bot.debug import log
from bot.api import listener, Event, command, A, Q3
from bot.config_handler import ConfigFile
import bot.database as database
import bot.const as const
```

### Plugin Configs
Including in UrTBot is a custom config handler, that allows any plugin to use a custom config file. All config files are read/wrote in JSON, but your plugin can interface with them as a dictionary/object. The following demonstrates a typical config usage:
    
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
Events are individual, none-duplicate named, containers that will "fire" when that event happens. They send data to listeners, which can then act on that data, separately from the event and its handler. To register an event, create a new `A.Event` object. To fire that event, simply call `myObj.fire(mydata)` where mydata is a dictionary (or similarly operable data structure) with any data your listeners might need.    
**Listeners**
Listeners are functions/classes/etc that want to know when an event, action or thing happens. They are directly tied to individual events, and are called whenever that event goes off. More than one listener may "listen" onto an event, and all will get called when the event is fired. To listen onto an event, use `A.addListener` or the preferred method of using the built-in decorator, `@listener`.
    
### Categories
Events are allowed to use categories to help plugins organize calls. Categories are separated inside an events namespace, by `_`'s. For example, `PLUGIN_TEST_EVENT` has ONE event, and TWO categories, namely 'EVENT' as the event, and 'PLUGIN'/'PLUGIN_TEST' as the categories. Another event may be called `PLUGIN_TEST_EVENTB`, and a listener hooked into PLUGIN or PLUGIN_TEST will get calls from BOTH events.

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