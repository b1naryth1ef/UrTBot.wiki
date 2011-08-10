Note: UrTBot is still very much in development. Because of this, there will probably be lots of changes in the future. Check back here for the latest API notes!

Creating a Mod:
Step 1: Create a new file, and place it in the ./mods/ directory. Make sure you "import api" on the mod.
Step 2: Register your mod with "h = api.Mod("MODNAME","MODVERSION")"
Step 3: Write the code. Make sure each function to be called allows for the input of an API object: `def func(api):`
Step 4: Register your hooks and commands (After your functions!/classes):
Hook:
`h.hookreg('HOOK',FUNCTION_TO_BE_CALLED)` 
Command:
`h.cmdreg('!CMD',FUNCTION_TO_BE_CALLED)`
Step 5: Test it by booting up the bot and running your command/hook.

Available Hooks:
kill - When someone kills someone else (Variables: Atk, Kil, Meth)
death - When someone dies (Variables: per, meth)
kick - When someone gets kicked
ban - When someone gets banned
conn - When someone connects (or reconnects) to the server
msg - When someone writes a message