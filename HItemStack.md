# How To Use

## HItemStack

HItemStack class is a new alternative to ItemStack. With this feature you can easily create and manage items.

## Example

```java
HItemStack hItemStack = new HItemStack(Material.DIAMOND_SWORD) // creates HItemStack with Material.DIAMOND
        .name("test") // changes name
        .glow(true) // sets glow status
        .addItemFlags(ItemFlag.HIDE_ENCHANTS) // adds item flag
        .addEnchant(Enchantment.DAMAGE_ALL, 1); // adds Enchantment.DAMAGE_ALL with level 1
```