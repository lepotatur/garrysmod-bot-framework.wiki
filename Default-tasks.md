### Default Tasks

There, as of writing, are six current default tasks. You can, of course, [make your own tasks if you wish](https://github.com/lepotatur/garrysmod-bot-framework/wiki/Custom-tasks).

### "moving"

Uses the map's built-in navmesh to maneuver the bot to an in-bounds vector set by changing the given bot's 'goal' variable (bot.goal = vector). If you do not set the bot's goal, the function won't work. 
Keep in mind that Gmod's pathfinding system is far from perfect and the bots cannot climb up ladders (as of writing this). If you think you can make a move function that works for ladders, then feel free to branch off of the default task.

### "staring"

Changes the bot's view angles so they look towards the bot's given 'goal' variable (bot.goal). They automatically lerp towards their target at a relatively slow speed. You can change this look speed by setting bot.vspd to a number value between 0 and 1 whereas 0 results in no movement and 1 is instant movement. A value like 0.2 for this is recommended.

### "hiding"

Makes the bot maneuver towards the nearest hiding spot defined by the map's navmesh.

### "shooting"

Makes the bot look at the bot's stored goal vector (bot.goal) and makes the bot do the equivalent of a human player holding the primary mouse button. If the bot's primary has no ammo left in the magazine, it will attempt to reload by doing the human equivalent of holding the 'R' button.

### "meleeing"

The bot maneuvers towards bot.goal using the navmesh and does the human equivalent of holding the primary mouse button. No reloading or anything, as this is designed specifically for stuff like crowbars.

### "wandering"

The bot maneuvers to a random position in the world using the navmesh.