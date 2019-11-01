# Command Permission Handler
  On this page, we'll cover the Command Permission Handler and what its role in the commands handling process is.

## Role
  The Command Permission Handler is used to determine if a CommandSender is able to execute. While the default permission handler is very basic, TNCH allows for custom permission handlers that may be as complex as needed.

## How it works
  The Command Permission Handler takes 2 arguments, CommandInformation and CommandSender. Using these two parameters, the Command Permission Handler returns a boolean based on whether or not the CommandSender is able to execute the specified command.

## Default
  The default Command Permission Handler simply returns the result of CommandSender's hasPermission method.