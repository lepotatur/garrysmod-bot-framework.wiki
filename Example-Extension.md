A simple extension that demonstrates core features.
```lua
require("bots") -- absolutely necessary if you plan on using the framework.

print("~~~~~~~~~~~~~~~~~~~~~~~~~~~~") -- ultimately unnecessary but looks cool
print("Example extension loaded!")
print("~~~~~~~~~~~~~~~~~~~~~~~~~~~~")

local target_gamemode = "Sandbox" -- for simplicity sake

bots.CreateExtension( -- register the extension
    target_gamemode,
    true,
    true
)

bots.CreateBehavior( -- create the behavior
    target_gamemode,
    function(bot)
        --bot.goal = player.GetHumans()[1]:GetPos()
        bot.task = "Moving to origin"
    end,
    "OriginMover", -- just the name of this behavior
    1
)

bots.CreateCustomTask("Moving to origin", function(bot, cmd)
    bot:PathTo(cmd, Vector(0, 0, 0), 100000, 0.1, 5000) -- pathfind to the (0, 0, 0) point of the map.
end)
```