# Creating a commands.yml File
  The commands.yml file is the groundwork for TNCH. This single file will outline what commands you have, what command executors you'll have to create, and what parameters your commands will require. Because this file is the lifeblood of TNCH, I think it's time for us to take a deep look at what the file actually consists of.

## Default File
  For this deep look, we'll be looking at the default commands.yml used for TNCH testing. The file source is located [here](https://paste.ubuntu.com/p/69pggTzVpS/).

## Naming Scheme
To start, you may be asking yourself, does it have to be called commands.yml? The answer is no. You may actually call it whatever you'd like, but commands.yml is the recommended naming scheme.

## Messages
  The first thing you'll see in commands.yml is the Messages section. This section contains all the message strings that TNCH uses during command handling, and command help providing. These are also the messages that are sent through the CommandTranslator for those of us who fancy our custom plugin messages.

### Parameter
  Inside Messages, is a section called Parameter. This section contains message that are used during parameter validation and parameter help formatting.

#### InvalidType

##### About
This message is sent when a player sends a parameter value that does not match the accepted value type. An example of this would be sending "1.0" when a parameter's accepted type is boolean.

##### Default
> Parameter "$parameter" is of type $parameter_type.

##### Translateable
> Yes

#### InvalidLength

##### About
This message is sent when a player sends a parameter value with a length greater than the max allowed.

##### Default
> The max length of parameter "$parameter" is $max_length.

##### Translateable
> Yes

#### ParameterOption

##### About
This is used in a command's help string to notate a parameter is optional.

##### Default
> \[$parameter]

##### Translateable
> Yes

#### ParameterRequired

##### About
This is used in a command's help string to notate a parameter is required.

##### Default
> \<$parameter\>

##### Translateable
> Yes

### Command
  Below the Parameter section, is a section called Command. This section contains all messages related to command handling and help.

#### CommandHelp

##### About
This message is sent when the user types help or ? after a command, or if they don't have the required parameters.

##### Default
> Correct usage: /$command $parameters - $description

##### Translateable
> Yes

#### Developer

##### About
This message is sent when a non-developer user attempts to execute a developer command.

##### Default
> You must be a developer to use that command.

##### Translateable
> Yes

#### Console

##### About
This message is sent when the console attempts to execute a command that is not console usable.

##### Default
> This command is not usable from console.

##### Translateable
> Yes

#### Player

##### About
This message is sent when a player attempts to execute a command that is not player usable.

##### Default
> This command is not usable from in-game.

##### Translateable
> Yes

#### InvalidPermission

##### About
This message is sent when a CommandSender attempts to execute a command they don't have permission for.

##### Default
> I'm sorry, but you're not allowed to use that command.

##### Translateable
> Yes

## Commands
  The commands section is the instruction set for TNCH. Based on this section, TNCH will determine what commands and sub commands to register and what parameters each command will be requiring. This file also determines things such as whether a command is console/player usable, whether tab completion will be enabled for a certain parameter, and what executor to use for each command. Each child node of the Commands Section should be the unique name of a command you wish to register for your plugin. In our example file, we want to register one command called "Hello." Now it's time to look at all of the options we're able to utilize for making our command more fleshed out.

### Alias
 The alias node provides alternative ways a CommandSender may access our command. In our example, /h, /e and /hello all link to the same command.

### Author
  This is the username of the person who created the command.

### Permission
  This is the permission node required to execute the command, or "" to allow anyone to execute it.

### Console
  This is whether or not the command may be used from the console.

### Player
  This is whether or not the command may be used by players in-game.

### Developer
  This is whether or not this command is a developer command. If set to true, only players with UUIDs passed to the CommandsHandler as "developers" may use it.

### Description
  This is the command's description for use in a command's help line.

### Executor
  This is the name of the Command Executor to run when this command is executed.

### Sub
  The sub node contains all sub commands for our command. Each child node of Sub should be the unique name of our command's sub command. In our example, we have one sub command called "World."

#### Short
  This is similar to alias, but it lets sub commands be called like actual commands. In our example /world is the same as /hello world.

### Params
 The params section should be affixed to the proper command. For instance, if you have a sub command, it should be affixed to it, or to the main command node if you don't have any sub commands. Each child node of the Params Section should be the unique name for each parameter of the command.

#### Order
  This is the order the parameter is in the arguments array. This is 0-based, meaning it starts with zero instead of one.

#### Validation
  This contains settings used to validate the value submitted by a CommandSender for the parameter.

##### Type
  This is the parameter value type. Valid types are: int, string, double, bigdecimal and boolean.

##### Max Length
  This is the max length of the parameter value. This is currently only used for the string type.

##### Regex
  This is used if you wish to use a regex expression to validate a given parameter value.

###### Use
  Whether or not to use Regex for parameter validation. If set to true, remember to fill out Statement correctly.

###### Statement
  This is the regex statement to use for parameter validation.

#### Optional
  Whether or not this parameter is optional. If not optional, users will be required to provide a value for this parameter before continuing command execution.

#### Complete
  Whether or not tab completion is enabled for this parameter. If set to true, CompleteType will have to be set to a valid tab completer identifier.

#### CompleteType
  This is the name of the tab completer to use for this parameter if Complete is set to true.

## Completion
  The Completion section is used to outline custom Tab Completers without needing to add them programmatically. It also let's you change the limit of TNCH-provided completers such as the "player" one. Each child node of Completion should be the unique name of the tab completer that will correlate with the CompleteType node under the Commands.Params Section.

### Limit
  The limit node is used to specify how many values should be suggested. This is mostly only useful for overriding TNCH-provided completers.

### Values
  The values node is a String list of values that will be suggested to the CommandSender for tab-completion.