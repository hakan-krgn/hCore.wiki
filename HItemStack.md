# How To Use

## HItemStack

HItemStack class is a new alternative to ItemStack. With this feature you can easily create and manage items.

## Example

```java
HItemStack myItem = new HItemStack(Material.DIAMOND_SWORD); // created a diamond sword
myItem.addEnchant(Enchantment.DAMAGE_ALL, 2); // added sharpness 2 to diamond sword
ItemMeta meta = myItem.getItemMeta(); // got meta of diamond sword
meta.setDisplayName("My Sword"); // renamed the sword
myItem.setItemMeta(meta); // applied changes to sword
```