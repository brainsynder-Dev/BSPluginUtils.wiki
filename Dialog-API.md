### Requirements

The Dialog API requires Minecraft **1.21.4+** (the version that introduced the client-side dialog
system). It also requires that **`PluginUtilities.initialize(plugin)`** has been called during
your plugin's `onEnable` — this is what selects the correct backend (Paper or Spigot) via
`ServerInformation#isPaper()`.

No additional dependencies are needed in your own plugin; everything is shaded into the jar.

### Initialization

```java
public final class MyPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        PluginUtilities.initialize(this); // required before any UniDialog call
    }
}
```

### Basic Usage

#### Notice dialog (single button)
```java
UniDialog.notice()
    .title("Server Notice")
    .body(b -> b.text().text("The server will restart in 5 minutes."))
    .action(a -> a.label("Got it").runCommand("/dismiss"))
    .open(player);
```

#### Confirmation dialog (yes / no)
```java
UniDialog.confirm()
    .title("Delete Home")
    .body(b -> b.text().text("Are you sure? This cannot be undone."))
    .yes(a -> a.label("Delete").runCommand("/delhome confirm"))
    .no(a -> a.label("Cancel"))
    .open(player);
```

#### Multi-action dialog (button grid)
```java
UniDialog.multiAction()
    .title("Choose Difficulty")
    .body(b -> b.text().text("Select the game difficulty:"))
    .columns(3)
    .action(a -> a.label("Easy").runCommand("/difficulty easy"))
    .action(a -> a.label("Normal").runCommand("/difficulty normal"))
    .action(a -> a.label("Hard").runCommand("/difficulty hard"))
    .exitAction(a -> a.label("Cancel"))
    .open(player);
```

#### Dialog list (grid of child dialogs)

Use `.opener()` to build a dialog without opening it, then pass it to a dialog list.

```java
DialogOpener helpPage = UniDialog.notice()
    .title("Help")
    .body(b -> b.text().text("Use /help to list all commands."))
    .opener(); // builds but does NOT open

DialogOpener rulesPage = UniDialog.notice()
    .title("Rules")
    .body(b -> b.text().text("Be respectful to other players."))
    .opener();

UniDialog.dialogList()
    .title("Main Menu")
    .dialog(helpPage)
    .dialog(rulesPage)
    .columns(2)
    .exitAction(a -> a.label("Close"))
    .open(player);
```

#### Server links dialog
```java
UniDialog.serverLinks()
    .title("Our Links")
    .columns(2)
    .exitAction(a -> a.label("Close"))
    .open(player);
```

### Inputs & Custom Actions

Inputs let players submit data. Register a server-side handler once (e.g. in `onEnable`), then
wire it to a button with `dynamicCustom`.

```java
// Register once:
UniDialog.registerAction("register_player", (uuid, inputs) -> {
    Player player = Bukkit.getPlayer(uuid);
    String name = inputs.get("playerName");
    boolean agreed = Boolean.parseBoolean(inputs.get("agreedToRules"));
    // ... handle submission
});

// Show the dialog:
UniDialog.notice()
    .title("Register")
    .body(b -> b.text().text("Fill in the form below:"))
    .input("playerName", i -> i.textInput()
        .label("Display name")
        .initial(player.getName())
        .maxLength(16))
    .input("agreedToRules", i -> i.booleanInput()
        .label("I agree to the rules")
        .initial(false))
    .action(a -> a.label("Submit").dynamicCustom("register_player"))
    .open(player);
```

#### Available input types

| Method | Description |
|---|---|
| `textInput()` | Single- or multi-line text field |
| `booleanInput()` | Toggle / checkbox |
| `numberRangeInput()` | Numeric slider with min/max/step |
| `singleOptionInput()` | Dropdown (one selection) |

#### Available action types

| Method | Description |
|---|---|
| `runCommand(cmd)` | Runs a command as the player |
| `suggestCommand(cmd)` | Fills the chat bar without running |
| `openUrl(url)` | Opens a URL in the browser |
| `copyToClipboard(text)` | Copies text to clipboard |
| `showDialog(opener)` | Opens another dialog |
| `dynamicRunCommand(template)` | Runs a command with `%inputKey%` substitution |
| `dynamicCustom(id)` | Fires a registered server-side handler |

### Body sections

Each call to `.body(...)` appends one section. You can mix text and item sections.

```java
UniDialog.notice()
    .title("Sword Info")
    .body(b -> b.item()
        .item(new ItemStack(Material.DIAMOND_SWORD))
        .description(d -> d.text("A very sharp sword."))
        .showTooltip(true))
    .body(b -> b.text().text("Deals 7 damage per hit."))
    .open(player);
```