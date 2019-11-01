# Parts of a Parameter
  On this page, we'll take a look at what goes into a command parameter and why they're useful.

## Example Command String
For the rest of the page, we'll be referencing the following command string as an example.

> /hello world <message> [player]

## Order
  The order is the place that a parameter is located within a command string. In the example command string, the "player" parameter is in spot 2, which is really spot 1 in our arguments array.

## Optional, or Not Optional
  There are two key categories of parameters, optional and required. If a parameter is optional, it is not required to execute the command string. However, if the parameter is required, the command string may not be executed unless it is provided. The two categories are generally notated with different symbols. In most cases, required parameters are placed inside of greater than and less than symbols in a command description. Alternatively, optional parameters are placed inside square brackets.

## Type
  A parameter type refers to the type of response required for said parameter be it string or decimal. In TNCH, the valid parameter types are string, boolean, int, double, boolean, and bigdecimal.

## Max Length
  This is the max length of the parameter value. This is currently only used by string parameter types.

## Tab Completer
  This is the name of the tab completer that is used. Tab completers provide suggested values for various parameters based on what the user has inputted for the specified parameter thus far.