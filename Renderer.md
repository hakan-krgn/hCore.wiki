# How To Use

## Renderer System

## Example

```java
HRenderer renderer = new HRenderer(location, 30,
        players -> players.stream().map(HumanEntity::getName).forEach(System.out::println),
        players -> players.stream().map(HumanEntity::getName).forEach(System.out::println),
        hRenderer -> System.out.println("everyone removed")
).showEveryone(true);

HCore.syncScheduler().every(1)
        .run(() -> renderer.render());
```