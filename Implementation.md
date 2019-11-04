# Implementation
  On this page, I'll describe how to successfully implement The New Commands Handler into your plugin from start to finish.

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
  <version>0.1.9.26</version>
</dependency>
```

### Non-Maven
If you don't use maven, you may still download the jar from the [packages page](https://github.com/TheNewEconomy/TheNewCommandsHandler/packages/).

## Into The Code
  Now that we've setup our reference to TNCH, we're able to continue forward with actual code. A good thing to note is the javadocs for TNCH are located [here](http://tnedocs.net/).

### Initializing
  Begin