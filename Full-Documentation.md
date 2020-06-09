Here's the full documentation in one place for simplicity's sake.  

### INDEX:  
TODO

***
# Bot names
## bots.AddNames(gamemode, vararg names)
If the given gamemode argument corresponds to "gmod.GetGamemode().Name", then however many string arguments you supply (after the gamemode parameter) will be added to the list of potential bot names for the framework.
## bots.getfreename()
Returns an unused name from the bots.names table.
## bots.SetBotNames(lst, gm)
If gm is equivalent to the current `gmod.GetGamemode().Name`, then the bots.names table gets set to lst. It's highly recommended that you use this method rather than setting the bots.names table directly for enhanced compatability with other mods using this framework.
# Behavior/Tasks
## bots.CreateCustomTask(name, func)
Creates a custom task. Func is a function that you supply with the parameters of: (bot, cmd). Bot is the bot it is called on and cmd is the CUserCmd which is used to allow movement.
## bots.
# Bot properties
## bot.goal
A 3d vector which defines the point to where a [default] task tells the bot to look/move to/etc. Necessary to set this for most of the default tasks. Other than "wander".
## bot.task
Set this to tell the framework the name of which task