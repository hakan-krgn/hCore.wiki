# How To Use

## Sign System

With this feature you can easily get inputs from players via sign gui.

## Example

```java 
public void openSign(Player player) {
    HSign sign = HCore.createSign(Material.SIGN_POST, "", "^^^^^^^^", "Write your", "friend name"); // creates sign
    sign.open(player); // opens sign to player
    
    sign.onComplete(lines -> { // runs when the player is closed the sign gui.
        String friend = lines[0]; // gets text from line 0
        player.sendMessage("Your friend name is " + friend); // and sends line 0 to players as message
    });
}
```