# How To Use

## Command System

With this feature you don't need plugin.yml commands anymore.

Just use it like 

```java 
HCore.registerCommands(new ExampleCommandClass("examplecommand", "alias", "anotheralias"));
```

## Hologram System

With this system you can create and manage client-side holograms easily.

Let's create an hologram with hCore

```java 
HHologram myHologram = HCore.createHologram("MyHologram", player.getLocation());
```

and then let's add some lines to it

```java 
myHologram.addLine("Hi ! That's the first line").addLine("And that's the second line");
```

our hologram is ready but there's a problem... Nobody can see it. Let's make the player able to see it.

```java 
myHologram.addPlayer(player);
```

At the final point our code should look like ;

```java
HHologram myHologram = HCore.createHologram("MyHologram", player.getLocation());
myHologram.addLine("Hi ! That's the first line").addLine("And that's the second line");
myHologram.addPlayer(player);
```





