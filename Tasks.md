Tasks are small, yet versatile methods used to tell a bot what to do, where to look, what keys to press, etc. that are called **incredibly frequently**.  
Only one task can be assigned to a bot at a time to prevent the bots trying to multitask. Tasks really exist to properly control bot movement (i.e. having the bot maneuver down a path) or to have them simulate a player input (like +attack or +use, FWTC)
If you want to tell the bot where to path to, it is **very highly** recommended that you use [behaviors](www.google.com) in order to drastically save resources. Behaviors are a whole other topic. Tasks should absolutely be brief functions that minimize resources whereas behaviors can be as long as needed.  
Tasks are assigned by changing a bot's defined 'task' variable. For instance, take the following bit of code:  

    hook.Add("PlayerInitialSpawn", "FWBotInitSpawn", function(ply)
        if ply:IsBot() then
            ply.goal = Vector(0, 0, 0)
            ply.task = "moving"
        end
    end)  

99% of the time, tasks will be assigned within behaviors, but those are a whole other topic that I'd recommend you check out.