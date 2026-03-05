

# Dialog System

A platform-transparent dialog API that works on both Spigot and Paper without any conditional imports.
Delegates automatically to the correct backend when `PluginUtilities.initialize(plugin)` is called in `onEnable`.

---

### Requirements

- Minecraft 1.21.6+
- BSPluginUtils shaded into your project

No additional dependencies are needed in your own plugin; everything is shaded into the jar.

---

## Setup

```java
@Override
public void onEnable() {
    PluginUtilities.initialize(this); // picks PaperDialogManager or SpigotDialogManager
}
```

---

## Dialog types

| Factory method | Dialog |
|---|---|
| `UniDialog.notice()` | Single action button |
| `UniDialog.confirm()` | Yes / No buttons |
| `UniDialog.multiAction()` | Grid of action buttons |
| `UniDialog.serverLinks()` | Server's configured links |
| `UniDialog.dialogList()` | Grid of buttons, each opening a child dialog |

---

## Common builder methods (all dialog types)

```java
UniDialog.notice()
    .title("Window Title")
    .canCloseWithEscape(false)           // prevent Escape dismiss (default: true)
    .afterAction(Dialog.AfterAction.CLOSE) // what happens after a button click
    .body(body -> body.text().text("Some info text."))
    .input("key", input -> input.textInput().label("Enter value"))
    .open(player);
```

### Body (`UniBodyBuilder`)

```java
.body(body -> body.text()                  // UniTextBody
        .text("Hello, world!")
        .width(200))

.body(body -> body.item()                  // UniItemBody
        .item(ItemBuilder.of(Material.DIAMOND).build())
        .description(text -> text.text("Shiny!"))
        .showTooltip(true))
```

### Inputs (`UniInputBuilder`)

The key is used as the placeholder in `dynamicRunCommand` patterns: `%key%`.

```java
.input("name",   input -> input.textInput().label("Username").maxLength(16))
.input("agree",  input -> input.booleanInput().label("Accept terms").initial(false))
.input("amount", input -> input.numberRangeInput().label("Amount").min(1).max(64).start(1))
.input("color",  input -> input.singleOptionInput().label("Color")
                               .option("Red", "red")
                               .option("Blue", "blue"))
```

---

## Notice dialog

```java
UniDialog.notice()
    .title("Welcome!")
    .body(body -> body.text().text("Thanks for joining the server."))
    .action(action -> action.label("Play!").runCommand("/spawn"))
    .open(player);
```

---

## Confirm dialog

```java
UniDialog.confirm()
    .title("Delete Home")
    .body(body -> body.text().text("This cannot be undone."))
    .yes(action -> action.label("Delete").runCommand("/delhome confirm"))
    .no(action -> action.label("Cancel"))
    .open(player);
```

---

## Multi-action dialog

```java
UniDialog.multiAction()
    .title("Settings")
    .columns(2)
    .action(action -> action.label("Fly").runCommand("/fly"))
    .action(action -> action.label("Speed").suggestCommand("/speed "))
    .exitAction(action -> action.label("Close"))
    .open(player);
```

---

## Dialog list

`dialogList` shows a grid of buttons, each opening a child dialog. Build child dialogs with `.opener()` instead of `.open()`.

```java
DialogOpener helpPage = UniDialog.notice()
        .title("Help")
        .body(body -> body.text().text("Use /help to see commands."))
        .action(action -> action.label("OK"))
        .opener();

DialogOpener settingsPage = UniDialog.multiAction()
        .title("Settings")
        .action(action -> action.label("Fly").runCommand("/fly"))
        .opener();

UniDialog.dialogList()
        .title("Main Menu")
        .columns(2)
        .dialog(helpPage)
        .dialog(settingsPage)
        .exitAction(action -> action.label("Close"))
        .open(player);
```

---

## Action button options (`UniActionBuilder`)

| Method | Effect |
|---|---|
| `.label(text)` | Button label |
| `.tooltip(text)` | Hover tooltip |
| `.width(px)` | Pixel width |
| `.runCommand(cmd)` | Runs command as player |
| `.suggestCommand(cmd)` | Puts command in chat bar without sending |
| `.openUrl(url)` | Opens URL in player's browser |
| `.copyToClipboard(text)` | Copies text to clipboard |
| `.showDialog(opener)` | Opens another dialog |
| `.dynamicRunCommand(template)` | Runs command with `%key%` placeholders filled from inputs |
| `.dynamicCustom(id)` | Triggers a server-side custom action handler |

---

## Custom action handlers

Register before opening any dialog that uses `dynamicCustom`.

```java
// Simple handler — receives player UUID + flat key→value map
UniDialog.registerAction("register", (uuid, values) -> {
    Player player = Bukkit.getPlayer(uuid);
    String name = values.get("name");
    boolean agreed = Boolean.parseBoolean(values.get("agree"));
    // ... process registration
});

// Full payload handler
UniDialog.registerAction("purchase", payload -> {
    Player player = Bukkit.getPlayer(payload.owner());
    String item = payload.textValue("item");
    // ... process purchase
});

// Namespaced
UniDialog.registerAction("myplugin", "warp", (uuid, values) -> {
    // ...
});
```

Use in a dialog:

```java
UniDialog.notice()
    .title("Register")
    .input("name",  input -> input.textInput().label("Username"))
    .input("agree", input -> input.booleanInput().label("Accept terms"))
    .action(action -> action.label("Submit").dynamicCustom("register"))
    .open(player);
```

### Unregistering

```java
UniDialog.unregisterAction("register");
UniDialog.unregisterAction("myplugin", "warp");
UniDialog.unregisterAllActions();
```

---

## Clearing a player's open dialog

```java
UniDialog.clearDialog(player.getUniqueId());
```
