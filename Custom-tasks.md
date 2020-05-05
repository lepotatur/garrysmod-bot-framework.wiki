### Want the bots to do something a little more specific than [the already defined default tasks](https://github.com/lepotatur/garrysmod-bot-framework/wiki/Default-tasks)? Fortunately for you, custom tasks can be very easily defined!  
Here is the sole function necessary to define a task:  
`bots.CreateCustomTask(name, function)`  
Whereas _name_ corresponds to a **UNIQUE STRING** that identifies your custom task. (e.g. "CustomExtRun")  
Whereas _function_ corresponds to a function with two key parameters; the first parameter given is the bot's player object, and the second parameter is the bot's CUserCmd. Here is an example of a custom task:  

    bots.CreateCustomTask("UniqueNameGoesHere", function(bot, cmd)
        bot:PathTo(cmd, bot.goal, 100000, 0.2, 100)
    end)
  
If you have no clue what bot:PathTo() is, then I highly suggest you check out the [bot meta page](https://github.com/lepotatur/garrysmod-bot-framework/wiki/Meta-commands).