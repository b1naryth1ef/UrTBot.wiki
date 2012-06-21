B1nzy is lazy and will get around to this eventually, for now and example:

```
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