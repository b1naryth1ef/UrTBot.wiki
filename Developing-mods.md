Please note, that UrTBot is still *very* much in development. Things are bound to change sometime in the future, so you should watch out for said changes, and make sure you keep your mods up to date!    
    
## Creating a Mod:    
Step 1: Create a new file, which should be named `mymod.py`. Drop it into the ./mods/ directory in your UrTBot directory.    
Step 2: Import the API handler (`from init import A`) and add the functions `init()` and `die()`.    
Step 3: Add your code, test, and distribute!    
    
## Few notes:    
* Don't conflict with other plugins
* Don't use print as your debugging system, please use A.debug(MyMsg, ModuleName)
* Don't override large functions, document your code well!

## Example Mod: 

    #ExampleMod.py
    from init import A
    
    def MyCmd(Obj, F): A.say('IT WORKS!') #Note this takes TWO vars in! The second being a bool (to be implemented later)
    def MyEvent(Obj): A.say('Events work!') #Note this takes only ONE var in!
    def init(): A.addCmd('!example', MyCmd, "Just an example!", 1)
    def die(): pass


Also see:    
[[API]]
[[Events]]