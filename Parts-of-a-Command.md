# Parts of a Command
 On this page, I'll be covering the parts of commands as defined in TheNewCommandsHandler.

## Information
_Each command contains information that tells TNCH how it should behave. Below we dive deeper into what each bit of information does and how it affects our command._

### Parameters
 Command parameters describe arguments passed to our command handlers which are used for command parsing. Parameters could be anything from decimal values to booleans to player names. Parameters are covered more in-depth on the Parts of a Parameter Page.

### Sub Commands
 Sub commands are commands that are child commands of a command. In the command /hello world hi, world is a sub command of the hello command. Sub commands contain all the information that a normal command contains.

### Aliases
  Command aliases are nicknames for commands that allow players to run the same command under different names. An example of this is /hello and /hi. Both commands run the same exact code and are classified as the same command, but are accessed via different names.

### Name
  Every command has a name. This is what identifies a command from every other one out there.

### Description
   Every command should have a description. This is your way of letting players know what you command does. An example command description for /hello is: "Used to say hello."

### Permission
  Most servers utilize a permissions plugin to help control access to specific functionality/commands. These plugins use something called a permission node. While optional, each command usually has a unique permission node that lets server owners control what players have access to what commands. An example permission node for /hello is "command.hello".

### Executor
  Each command has an executor. This is the brain of the command. It's the code that run when a command is executed by a player, or the console. IN TNCH's executors are provided by the implementing plugins and assigned via the commands.yml file. Executors are explained more here.

### Author
  This is the username of the person who wrote the command.

### Tab Completer
  A Tab Completer contains the code that is ran when tab-completion values should be provided to a user typing a command. This allows for quick suggestions to players while also reducing the typing requirements for a command. Tab Completers are outlined in more detail here.