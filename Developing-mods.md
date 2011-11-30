Please note, that UrTBot is still *very* much in development. Things are bound to change sometime in the future, so you should watch out for said changes, and make sure you keep your mods up to date!    
    
# Creating a Mod:    
Step 1: Create a new file, and place it in the ./mods/ directory.       
Step 2: Simply type `from init import A` at the head of your file.    
Step 3: Code using A as your API pointer! Thats about it... Please try and follow the following coding standards:    

* Don't conflict with other plugins
* Don't use print as your debugging system, please use A.debug(MyMsg, ModuleName)
* Don't override large functions, document your code well!
 
Also see:    
[[API]]
[[Events]]