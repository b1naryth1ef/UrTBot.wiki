Please note, that UrTBot is still *very* much in development. Things are bound to change sometime in the future, so you should watch out for said changes, and make sure you keep your mods up to date!    
    
# Creating a Mod:    
Step 1: Create a new file, and place it in the ./mods/ directory.    
Step 2: Add the following to your file:    

    _name = "MyModuleName"
    _author = "MyName"
    _version = 0.1
  
Step 3: The way we pass our API object is a little different, but works well. All you need is a function called init, which takes in an api object (`def init(a): pass`). We highly recommended globalizing the API object, so your functions can use it.    
Step 4: Read the [[API]] docs to learn more about how to add commands, listen on events, and even add your own events.    
Step 5: Thats all!    
Also see:    
[[API]]
[[Events]]