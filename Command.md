# How To Use

## Command System

With this feature you don't need plugin.yml commands anymore.

Just use it like example.

## Example 

```java
public class ExampleCommand extends HCommandExecutor {

    public ExampleCommand(@NotNull String command, @NotNull String... aliases) {
        super(command, null, aliases); // creates a command with name "command" and with aliases "aliases"
    }

    @Override
    public void onCommand(@NotNull CommandSender commandSender, @NotNull String[] args) {
        if (commandSender instanceof Player) { // if commendSender is a player
            Player player = (Player) commandSender; // casts commandSender as player
            player.sendMessage(args[0]); // and sends argument 0 to the player as message
        }
    }
}
```

```java 
HCore.registerCommands(new ExampleCommand("examplecommand", "example", "ex")); // registers ExampleCommand as "examplecommand" with aliases "example" and "ex" all three usages will trigger the ExampleCommandClass without any problem.
```