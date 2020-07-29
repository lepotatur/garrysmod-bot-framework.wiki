Registers an extension for the framework. This is important for storing extension-related info. Also returns the extension after being called so you can modify it on-the-fly.

gamemode is the gmod.GetGamemode().Name string that your extension corresponds to. E.g "Sandbox" or "Trouble in Terrorist Town"

debug is a boolean which enable extra error printing.

doors is a boolean that globally enables/disables bots opening doors. You can disable a bot opening doors manually.

extension_name is a string that will be used to track your extension easier.
