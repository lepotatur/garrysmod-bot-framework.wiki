Behaviors are essentially conditional timers. They're only called on the specified gamemode and mostly just exist to assign tasks to bots and are typically performance-heavy in order to serve [tasks](https://github.com/lepotatur/garrysmod-bot-framework/wiki/Tasks). For instance, a behavior would be used to find all guns on the ground on the map (every 10 seconds maybe) and then assign the bot.nearestGun so that your custom task only has to maneuver the bot over to the weapon to pick it up.  
  
`bots.CreateBehavior(gm, behavior, bname, freq)`
  
`gm` = Gamemode name. Corresponds with `gmod.GetGamemode().Name`. I.e "Sandbox" or "Trouble in Terrorist Town". Always case sensitive.  
`behavior` = your function that is called on each bot. This function is supplied a '`bot`' argument.  
`bname` = name of the behavior for organization purposes  
`freq` = how often, in seconds, that this behavior is called.  

***
### Example: 
```lua
bots.CreateBehavior(
    target_gamemode,
    function(bot)
        bot.goal = player.GetHumans()[1]:GetPos()
        bot.task = "moving"
    end,
    "FirstPlayerFollower",
    0.01
)
```
