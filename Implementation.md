# Implementation
  On this page, I'll describe how to successfully implement The New Commands Handler into your plugin from start to finish.

## Before Going Further
 Please make sure you have read [Creating a commands.yml](https://github.com/TheNewEconomy/TheNewCommandsHandler/wiki/Creating-a-commands.yml-File) before continuing to read this page. The commands.yml file is required for TNCH to work properly.

## Getting Started
  Before we're able to begin to implement TNCH, we must first reference it. I highly recommend using Maven for this. Before continuing with maven, remember to follow the [Github Maven Auth Guide](https://help.github.com/en/articles/configuring-apache-maven-for-use-with-github-package-registry#authenticating-to-github-package-registry).

### Maven Information
```xml
<repository>
    <id>tne-github</id>
    <url>https://maven.pkg.github.com/TheNewEconomy/packages/</url>
</repository>

<dependency>
  <groupId>net.tnemc</groupId>
  <artifactId>TNCH</artifactId>
  <version>0.1.9.28</version>
</dependency>
```

### Non-Maven
If you don't use maven, you may still download the jar from the [packages page](https://github.com/TheNewEconomy/TheNewCommandsHandler/packages/).

## Into The Code
  Now that we've setup our reference to TNCH, we're able to continue forward with actual code. A good thing to note is the javadocs for TNCH are located [here](http://tnch.tnedocs.net/).

### Initializing
  We will begin our implementation by initializing the CommandsHandler.

#### Examplanation
  Here we are initializing the CommandsHandler in our onEnable method. We are utilizing the "CommandsHandler(JavaPlugin plugin, FileConfiguration commandsFile)" constructor which takes our plugin's instance and the FileConfiguration object of our commands.yml file. Although, there's a variety of constructors to choose from depending on your use-case. You may find more details about the various constructors [here](http://tnch.tnedocs.net/net/tnemc/commands/core/CommandsHandler.html#constructor.detail).

```java
CommandsHandler handler;

  @Override
  public void onEnable() {
    handler = new CommandsHandler(this, YamlConfiguration.loadConfiguration(new InputStreamReader(getResource("commands.yml"))));
  }
```

### Handling Command Execution
  In order to activate command handling, we must call the CommandHandler's handle method. To do this we simply override JavaPlugin's onCommand method. The handle method utilizes the same parameters as onCommand. Here's how simple it is to handle commands with TNCH.

#### Examplanation

```java
  @Override
  public boolean onCommand(CommandSender sender, Command command, String label, String[] arguments) {
    return handler.handle(sender, command, label, arguments);
  }
```

### Handling Tab Completion
  In order to activate tab completion, we must call the CommandHandler's tab method. To do this we simply override JavaPlugin's onTabComplete method. The tab method utilizes the same parameters as onTabComplete. Here's how simple it is to handle tab completion.

#### Examplanation

```java
  @Override
  public List<String> onTabComplete(CommandSender sender, Command command, String alias, String[] arguments) {
    return handler.tab(sender, command, alias, arguments);
  }
```

### Adding our Executors
  For each command outlined in commands.yml, you'll notice we have the following node: 
> Executor: "hello_exe"

This tells the command manager to execute the CommandExecution instance that is attached to the name "hello_exe." So now we need to create this CommandExecution instance and add it to our instance of the CommandsHandler class. Because the CommandExecution interface is a FunctionalInterface we are able to do this in two different ways.

#### Lambda
  The first method of adding an executor is with a lambda expression. To do this we are able to use the .addExecutor method or when we initialize our CommandsHandler we're able to use the builder pattern with .withExecutor. Now we'll make a simple executor that sends the CommandSender the word "Kappa" in red text.

##### addExecutor
  Here is the code using the .addExecutor method.

```java
    handler.addExecutor("hello_exe", ((commandSender, command, label, strings) ->{
      commandSender.sendMessage(ChatColor.RED + "Kappa");
      return true;
    }));
```

##### .withExecutor
  And now for the same code, but instead we're using the .withExecutor for the builder pattern.

```java
handler = new CommandsHandler(this, YamlConfiguration.loadConfiguration(new InputStreamReader(getResource("commands.yml")))).withExecutor("hello_exe", ((commandSender, command, label, strings) ->{
      commandSender.sendMessage(ChatColor.RED + "Kappa");
      return true;
    }));
```

##### Thoughts
  While both methods give the exact same results, the coding style is up to you, the plugin developer.

#### Separate Class
  The secondary way we're able to create a new executor is by creating a new class that implements the CommandExecution interface. Again, we're able to do this with the .addExecutor method, or with the .withExecutor method.

##### HellExecutor.java

```java
public class HelloExecutor implements CommandExecution {
  @Override
  public boolean execute(CommandSender commandSender, Command command, String label, String[] strings) {
    commandSender.sendMessage(ChatColor.RED + "Kappa 2");
    return true;
  }
}
```

##### addExecutor
  Here is the code using the .addExecutor method.

```java
    handler.addExecutor("hello_exe", new HelloExecutor());
```

##### .withExecutor
  And now for the same code, but instead we're using the .withExecutor for the builder pattern.

```java
handler = new CommandsHandler(this, YamlConfiguration.loadConfiguration(new InputStreamReader(getResource("commands.yml")))).withExecutor("hello_exe", new HelloExecutor());
```

### Adding a Translator
  Now that we've added our executors, it's time to think about translation. This isn't required, but it's certainly expected by server owners that their plugins are able to translate messages. This is why TNCH allows developers to control translations on their own, or leave it up to the default ones in commands.yml which of course may be modified by the server owners if you wish. A translator will take a node passed to it by TNCH and return an Optional containing the translated String, or an empty Optional if we don't wish to handle the translation for said node. A list of nodes that are passed to the translator may be found on the [Command Translator Page](https://github.com/TheNewEconomy/TheNewCommandsHandler/wiki/Command-Translator#translateable-nodes). Again, translators may be used in the builder pattern using .withTranslator, separately with .setTranslator. As CommandTranslator is also a functional interface, we may again implement it in a new class file, or using a lambda expression. For this examplanation, we'll be using the .withTranslator method and a lambda expression.

#### Examplanation
```java
handler = new CommandsHandler(this, YamlConfiguration.loadConfiguration(new InputStreamReader(getResource("commands.yml")))).withTranslator((message)->{
      //We only want to translate the message for node Messages.Command.Developer
      if(message.equalsIgnoreCase("Messages.Command.Developer")) {
        return Optional.of(ChatColor.RED + "Translated Message Test: You must be a developer for this command.");
      }
      return Optional.empty();
    });
```

In this examplanation, we're only returning a translation for the node Messages.Command.Developer. This corresponds to the same node found in commands.yml.

![commands.yml image](https://i.imgur.com/PXkUL1K.png)

This means that instead of the CommandSender receiving "You must be a developer to use that command." when they attempt to run a developer command, they'll receive "Translated Message Test: You must be a developer for this command."

### Pulling it all Together
  Now that we've add all of our executors, we've initialized our CommandsHandler and we're content with our Translator we're able to load the CommandsHandler. To do this we simply make one additional method call. As is true with everything in TNCH we're able to add this as a method call on its own, or we're able to utilize the builder pattern. I'll cover both just in case.

#### Method Call
 In order to get our CommandsHandler ready for command handling we'll call the load method. This is how quick it is to write.

##### Examplanation

```java
handler.load();
```

#### Builder Pattern
  Alternatively, it's just as quick with the builder pattern method.

##### Examplanation

```java
handler = new CommandsHandler(this, YamlConfiguration.loadConfiguration(new InputStreamReader(getResource("commands.yml")))).withTranslator((message)->{
      if(message.equalsIgnoreCase("Messages.Command.Developer")) {
        return Optional.of(ChatColor.RED + "Translated Message Test: You must be a developer for this command.");
      }
      return Optional.empty();
    }).withExecutor("hello_exe", ((commandSender, command, label, strings) ->{
      commandSender.sendMessage(ChatColor.RED + "Kappa");
      return true;
    })).loadEverything();
```