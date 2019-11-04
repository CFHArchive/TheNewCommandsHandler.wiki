# Command Translator
  On this page, we'll cover the Command Translator and what its role in the commands handling process is.

## Role
  The role of the Command Translator is to take a configuration node and attempt to translate it to human-readable string. While the Command Translator is not required, it allows implementing plugins to provide custom translations for command messages, descriptions and aliases.

## Translateable Nodes
  Select nodes are translatable. The following is a table of translatable nodes.

| Node                                 | Additional Notes                                                           |
|--------------------------------------|----------------------------------------------------------------------------|
| Messages.Parameter.InvalidType       |                                                                            |
| Messages.Parameter.InvalidLength     |                                                                            |
| Messages.Parameter.ParameterOption   |                                                                            |
| Messages.Parameter.ParameterRequired |                                                                            |
| Messages.Command.CommandHelp         |                                                                            |
| Messages.Command.Developer           |                                                                            |
| Messages.Command.Console             |                                                                            |
| Messages.Command.Player              |                                                                            |
| Messages.Command.InvalidPermission   |                                                                            |
| Commands.\<Name\>.Alias                | Used to provide custom aliases from a source other than commands.yml.      |
| Commands.\<Name\>.Description          | Used to provide custom descriptions from a source other than commands.yml. |
