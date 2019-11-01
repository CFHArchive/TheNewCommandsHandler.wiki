# Tab Completer
On this page, we'll cover the Tab Completers and their role in the commands handling process is.

## Role
  Tab Completers are used to provide generated values for tab-completion based on partial player input for specific parameters. This then allows the player to see suggested values and quickly choose one saving time, and typing.

## How It Works
  Each Tab Completer is provided 3 parameters for their complete method. These parameters are CommandSender, CommandSearchInformation, and the string containing the value written for the parameter thus far, or an empty string if nothing has been typed for the said parameter so far. Based on these values the completer will return a LinkedList of strings for values to suggest to the CommandSender.

## Default
  By default, TNCH only provides two default Tab Completers for now. The first one is sub commands, which lets TNCH suggest a command's sub commands to players. The second completer is for player names.