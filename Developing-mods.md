Note: UrTBot is still very much in development. Because of this, there will probably be lots of changes in the future. Check back here for the latest API notes!    
    
# Creating a Mod:    
Step 1: Create a new file, and place it in the ./mods/ directory.    
Step 2: At the top of your mod file add the following:    

    from main import Api #imports the API Class from the bot/wrapper    
    a = Api() #Starts a custom API wrapper for your plugin.    
     
Step 3: Write some code! Use the [[API]] docs too interact with UrT! Most (if not everything) is handled by your API() object. For instance, sending code is as easy as `a.say("Hi!")`.        
Step 4: Next, you'll need to register commands and events inside your script. The formatting for this is simple, each function which is called by an event or command (or both) should have both `funcname_events` and `funcname_commands` both of which are dictionaries, like so:

    def function(obj): a.say("Words...")    
    sayer_events = {"msg",function}    
    sayer_commands = {"!say",function}    
     
After registering all the commands, you need a list to identify each function. Simply put, just add a list called "_funcs" and add the stringed name of each function that should be registered (each one needs _events and _commands to be registered correctly). Also to note: You will need a _name variable and _unload function to run it. The former should be a string'd name of your "module", and the latter should be a script to run on unloading or shutting down the bot.     
Step 5: Test the bot!    
    
An example script:      

    from main import Api
    a = Api()

    def sayhi(obj):
        a.say("Hi!")
    sayhi_events("")
    sayhi_commands("!hi")

    
Also see:    
[[API]]