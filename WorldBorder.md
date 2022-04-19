# How To Use

## WorldBorder System

With this feature you can easily create WorldBorders for players.


## Example

```java
HWorldBorder myBorder = HCore.createBorder(player.getLocation(), 20, 0,0,0,0, HBorderColor.BLUE); // created a blue worldborder at player's location
myBorder.show(player); //showed world border for player
System.out.println(myBorder.getCenter()); // printed the center location of border
```