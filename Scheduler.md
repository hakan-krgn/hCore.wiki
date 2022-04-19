# How To Use

## Scheduler System

This feature allows you to easily create sync/async schedulers.

## Example

```java
HCore.syncScheduler().every(1)
    .run(() -> System.out.println("This works on every 1 tick."));


HCore.asyncScheduler().every(1)
    .run(() -> System.out.println("This works on every 1 tick. That's async"));
```