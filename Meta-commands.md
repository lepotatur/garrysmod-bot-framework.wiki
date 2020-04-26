# There are a few important meta commands to make your life significantly easier when creating an addon using this framework. 

## Player meta table functions:

### Player:LookAt(Vector position, CUserCmd cmd, number rate)

This function provides an easy method to force a bot to look at the given position. The cmd parameter is a CUserCmd. The rate parameter is a float value between 0 and 1 which is used for more player-like rotation. Setting rate to 1 makes the bot instantly snap its view onto the given position, whereas a value such as 0.2 makes the bot slowly (and fluidly) face the position. **Notice: This also changes the forward movement angles; i.e. a bot cannot be both navigating a path and looking at at a player. There is no current way (that I am aware of) to solve this.**

### Player:FollowPath(CUserCmd cmd, Vector goal, number speed, number turnspeed, number stopatdist)

This method's purpose is simple: use the bot's nav entity to create a path to the given goal, then walk along the path towards the target. The method adjusts the cmd parameter to actually simulate the movement. The bot will attempt to move at "speed" and will use "turnspeed" (float from 0 -> 1) to dictate how fast it should rotate to face the next point. If the bot is within "stopatdist" squared, then the method will return true. Otherwise, it will return false.

### Player:MoveToHidingSpot(CUserCmd cmd, boolean crouch)

Internally uses Player:FollowPath() to maneuver the bot to the nearest marked hiding spot. The second parameter is self-explanatory.

### Player:InitializeBot()

An internal method used to initialize a player entity as a framework bot. This sets up important variables. I don't recommend you call this unless if you know what you're doing.

### Player:CreateNavigator()

Creates a nextbot navigator entity to enable pathing for the bot. If there already is one assigned to this bot, then it will be removed and the bot will be assigned a new one.