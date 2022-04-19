# How To Use

## Command System

With this feature you don't need plugin.yml commands anymore.

Just use it like example.

## Example 

```java 
HCore.registerCommands(new ExampleCommandClass("examplecommand", "example", "ex")); // registered ExampleCommandClass as "examplecommand" with aliases "example" and "ex" all three usages will trigger the ExampleCommandClass without any problem.
```