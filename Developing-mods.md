Note: UrTBot is still very much in development. Because of this, there will probably be lots of changes in the future. Check back here for the latest API notes!    
    
# Creating a Mod:    
Step 1: Create a new file, and place it in the ./mods/ directory.    
Step 2: At the top of your mod file add the following:: 
```
from main import Api
a = Api()
```    
Step 3: Write some code! Use the [[API]] docs too interact with UrT! You can have more then one "event handler" or "command handler" in one mod. You could have !ping and !pong both setup. Each "handler" should be its own function, which takes in an Event Object, (which in the case of commands will be a Event.Message object).    
Step 4: Register your event and command hooks like so:    
```
a.register("command",("!123",myfunction))
```    
OR    
```
a.register("event",("kill",myfunction))
```    
Note: Although myfunction looks like a variable, it's really just a function without the ()    
Step 5: Test the bot!    
    
An example script:      

    from main import Api
    a = Api()
    
    def sayhi(obj):
        a.say("Hi!")
    a.register("command",("!hi",sayhi))

    
Also see:    
[[API]]