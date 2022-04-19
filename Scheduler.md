# How To Use

## Scheduler System

This feature allows you to easily create sync/async schedulers.

## Example

```java
HCore.syncScheduler().every(1) // created an sync scheduler which works on every 1 tick
    .run(() -> System.out.println("This works on every 1 tick.")); // trigger


HCore.asyncScheduler().every(1) // created an async scheduler which works on every 1 tick
    .run(() -> System.out.println("This works on every 1 tick. That's async")); // trigger
```