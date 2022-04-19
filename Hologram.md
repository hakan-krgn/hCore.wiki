# How To Use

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

## Example

```java
HHologram myHologram = HCore.createHologram("MyHologram", player.getLocation()); // created a HHologram object with text "MyHologram" at player's location
myHologram.addLine("Hi ! That's the first line").addLine("And that's the second line"); // added two lines to hologram
myHologram.addPlayer(player); // allowed player to see the hologram
```