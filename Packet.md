# How To Use

## Packet System

You can easily send packets to specific players or listen packets.

## Examples

### How to send a packet to player
```java
HCore.sendPacket(player, new PacketPlayOutArmAnimation()); // sent PacketPlayOutArmAnimation() packet to player

HCore.sendPacket(player, new PacketPlayInAdvancements()); // sent PacketPlayInAdvancements() packet to player
```

### How to listen of any packet
```java
@EventHandler
public void onPacketEvent(@Nonnull PacketEvent event) {
    PacketPlayInAbilities packet = event.getPacket();
    System.out.println(packet.a());
}
```