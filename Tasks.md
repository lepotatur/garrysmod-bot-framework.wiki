Tasks are small, yet versatile methods used to tell a bot what to do, where to look, what keys to press, etc. that are called **incredibly frequently**.  
Only one task can be assigned to a bot at a time to prevent the bots trying to multitask. Tasks really exist to properly control bot movement (i.e. having the bot maneuver down a path) or to have them simulate a player input (like +attack or +use, FWTC)
If you want to tell the bot where to path to, it is **very highly** recommended that you use [behaviors](https://github.com/lepotatur/garrysmod-bot-framework/wiki/Behaviors) in order to drastically save resources. Tasks should be brief functions (that minimize resource usage) whereas behaviors should be as long as you need.  
Tasks are assigned by changing a bot's defined 'task' variable. For instance, take the following bit of code:  
```lua
    hook.Add("PlayerInitialSpawn", "FWBotInitSpawn", function(ply)
        if ply:IsBot() then
            ply.goal = Vector(0, 0, 0)
            ply.task = "moving"
        end
    end)  
```
99% of the time, tasks will be assigned within [behaviors](https://github.com/lepotatur/garrysmod-bot-framework/wiki/Behaviors), but those are a whole other topic that I'd recommend you check out.