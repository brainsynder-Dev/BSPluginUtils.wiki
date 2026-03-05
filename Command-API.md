# Command System

The command system provides a fluent builder API for registering commands without touching `plugin.yml`.<br>
Use the `CommandClass` interface to keep each command in its own file.

---

### Inline (single-file, good for small plugins)

```java
CommandBuilder.create("heal")
        .withDescription("Heal yourself or another player")
        .withPermission("example.heal")
        .withArguments(new PlayerArgument("target").setOptional(true))
        .executesPlayer((player, args) -> {
            Player target = args.getOrDefault("target", player);
            target.setHealth(target.getMaxHealth());
            player.sendMessage("§aHealed " + target.getName() + ".");
        })
        .register(this);
```

### Per-class (recommended)

Implement `CommandClass`, override `build()`, and register with one line in `onEnable`.

```java
public class HealCommand implements CommandClass {
    @Override
    public CommandBuilder build() {
        return CommandBuilder.create("heal")
                .withDescription("Heal yourself or another player")
                .withPermission("example.heal")
                .withArguments(new PlayerArgument("target").setOptional(true))
                .executesPlayer((player, args) -> {
                    Player target = args.getOrDefault("target", player);
                    target.setHealth(target.getMaxHealth());
                    player.sendMessage("§aHealed " + target.getName() + ".");
                });
    }
}
```

```java
// onEnable
new HealCommand().register(this);
```

---

## Permissions

```java
.withPermission("example.heal")          // custom node
.withPermission(CommandPermission.OP)    // OP only
.withPermission(CommandPermission.NONE)  // no restriction (default)
```

## Aliases

```java
CommandBuilder.create("gm")
        .withAliases("gamemode")
        ...
```

## Requirements

Use `withRequirement` for conditions that aren't permission-based (e.g. player-only):

```java
CommandBuilder.create("tp")
        .withRequirement(sender -> sender instanceof Player)
        ...
```

## Executors

| Method | Runs for |
|---|---|
| `.executes(executor)` | Any sender |
| `.executesPlayer(executor)` | Players only |
| `.executesConsole(executor)` | Console only |

```java
.executes((sender, args) -> { ... })
.executesPlayer((player, args) -> { ... })
.executesConsole((console, args) -> { ... })
```

---

## Arguments

All argument types live in `command.arguments`.

### Standard types

| Class | Parsed type | Notes |
|---|---|---|
| `StringArgument` | `String` | Single token |
| `GreedyStringArgument` | `String` | Joins all remaining tokens; must be last |
| `BooleanArgument` | `boolean` | |
| `IntegerArgument` | `int` | |
| `LongArgument` | `long` | |
| `FloatArgument` | `float` | |
| `DoubleArgument` | `double` | |
| `PlayerArgument` | `Player` | Online players only |
| `WorldArgument` | `World` | |
| `EnumArgument<T>` | `T extends Enum` | Auto-suggests all enum values |
| `IntegerRangeArgument` | `IntegerRange` | Accepts `5` or `1..10` |
| `DoubleRangeArgument` | `DoubleRange` | Accepts `1.5` or `0.0..2.0` |
| `EntitySelectorArgument` | varies | See factory methods below |

### Optional arguments

```java
new PlayerArgument("target").setOptional(true)
```

Retrieve with a fallback:

```java
Player target = args.getOrDefault("target", player);
```

### EnumArgument

```java
CommandBuilder.create("gm")
        .withArguments(
                new EnumArgument<>("mode", GameMode.class),
                new PlayerArgument("target").setOptional(true)
        )
        .executesPlayer((player, args) -> {
            GameMode mode = args.get("mode");
            Player target = args.getOrDefault("target", player);
            target.setGameMode(mode);
        });
```

### GreedyStringArgument

Captures everything after the previous argument. Must be the last argument.

```java
CommandBuilder.create("broadcast")
        .withAliases("bc")
        .withPermission(CommandPermission.OP)
        .withArguments(new GreedyStringArgument("message"))
        .executes((sender, args) -> {
            String message = args.get("message");
            Bukkit.broadcastMessage("§6[Broadcast] §f" + message);
        });
```

### EntitySelectorArgument

```java
EntitySelectorArgument.onePlayer("target")    // → Player
EntitySelectorArgument.oneEntity("target")    // → Entity
EntitySelectorArgument.manyPlayers("targets") // → Collection<Player>
EntitySelectorArgument.manyEntities("targets")// → Collection<Entity>
```

### CustomArgument

Wraps any base argument and transforms its value. Throw `ArgumentParseException` to show an error.

```java
Argument<String> displayNameArg = new CustomArgument<>(
        new StringArgument("player"),
        info -> {
            Player target = Bukkit.getPlayerExact(info.input());
            if (target == null) throw ArgumentParseException.fromString("Player not online: " + info.input());
            return target.getDisplayName();
        }
).replaceSuggestions(ArgumentSuggestions.of(info ->
        Bukkit.getOnlinePlayers().stream().map(Player::getName).toList()
));
```

### LiteralArgument

Matched as a fixed keyword but **not** added to `CommandArguments`. Useful as branching tokens inside a subcommand tree rather than top-level subcommands.

---

## Suggestions

```java
// Static list
.replaceSuggestions(ArgumentSuggestions.of(info -> List.of("foo", "bar")))

// Dynamic — SuggestionInfo exposes: sender, previousArgs, currentInput
.replaceSuggestions(ArgumentSuggestions.of(info ->
        Bukkit.getOnlinePlayers().stream().map(Player::getName).toList()
))

// Append to existing suggestions instead of replacing
.includeSuggestions(ArgumentSuggestions.of(info -> List.of("extra")))
```

---

## Subcommands

Call `.withSubcommand(CommandBuilder)` to nest commands. The system handles routing and tab-completion automatically.

### Per-class pattern with subcommands

Keep every subcommand as a private builder method inside the command's class:

```java
public class AdminCommand implements CommandClass {

    @Override
    public CommandBuilder build() {
        return CommandBuilder.create("admin")
                .withDescription("Admin utility commands")
                .withPermission("example.admin")
                .withSubcommand(buildInfo())
                .withSubcommand(buildKick())
                .withSubcommand(buildFly());
    }

    // /admin info <player>
    private CommandBuilder buildInfo() {
        return CommandBuilder.create("info")
                .withArguments(new PlayerArgument("target"))
                .executes((sender, args) -> {
                    Player target = args.get("target");
                    sender.sendMessage("§eName: §f" + target.getName());
                    sender.sendMessage("§eGamemode: §f" + target.getGameMode().name().toLowerCase());
                    sender.sendMessage("§eWorld: §f" + target.getWorld().getName());
                    sender.sendMessage("§eHealth: §f" + String.format("%.1f", target.getHealth()));
                });
    }

    // /admin kick <player> [reason…]
    private CommandBuilder buildKick() {
        return CommandBuilder.create("kick")
                .withPermission("example.admin.kick")
                .withArguments(
                        new PlayerArgument("target"),
                        new GreedyStringArgument("reason").setOptional(true)
                )
                .executes((sender, args) -> {
                    Player target = args.get("target");
                    String reason = args.getOrDefault("reason", "You have been kicked.");
                    target.kickPlayer("§c" + reason);
                    sender.sendMessage("§aKicked §e" + target.getName() + "§a: " + reason);
                });
    }

    // /admin fly set <player> <true|false>
    // /admin fly toggle <player>
    private CommandBuilder buildFly() {
        return CommandBuilder.create("fly")
                .withSubcommand(CommandBuilder.create("set")
                        .withArguments(new PlayerArgument("target"), new BooleanArgument("value"))
                        .executes((sender, args) -> {
                            Player target = args.get("target");
                            boolean value = args.get("value");
                            target.setAllowFlight(value);
                            target.setFlying(value);
                            sender.sendMessage("§aFlight §f" + (value ? "enabled" : "disabled") + "§a for §e" + target.getName() + "§a.");
                        })
                )
                .withSubcommand(CommandBuilder.create("toggle")
                        .withArguments(new PlayerArgument("target"))
                        .executes((sender, args) -> {
                            Player target = args.get("target");
                            boolean next = !target.getAllowFlight();
                            target.setAllowFlight(next);
                            target.setFlying(next);
                            sender.sendMessage("§aToggled flight for §e" + target.getName() + "§a.");
                        })
                );
    }
}
```

---

## Exceptions

| Exception | Purpose |
|---|---|
| `CommandException` | Thrown from an executor; message shown in red to the sender |
| `ArgumentParseException` | Thrown from a `CustomArgument` parser; message shown in red |

```java
// In an executor
throw new CommandException("You must be in a valid region.");

// In a CustomArgument parser
throw ArgumentParseException.fromString("Player not online: " + info.input());
```
