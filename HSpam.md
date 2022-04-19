# How To Use

## HSpam 

Check the player is spamming or not.

## Example

```java
if (HCore.spam("ui_click_" + player.getUniqueId(), 1000)) // returns true if this ID was used 1000 milliseconds ago or more recently
    return;
```