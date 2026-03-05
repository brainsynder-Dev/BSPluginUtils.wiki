## AnvilGUI

An anvil-based text input GUI. The player types in the rename field; you read the text in the click handler.

### Minimal example

```java
AnvilGUI.builder()
        .plugin(this)
        .title("Enter a name")
        .text("default text")           // pre-filled rename field
        .onClick((slot, state) -> {
            if (slot == AnvilGUI.Slot.OUTPUT) {
                String input = state.text();
                player.sendMessage("You typed: " + input);
                return List.of(AnvilGUI.ResponseAction.close());
            }
            return List.of();
        })
        .open(player);
```

### Builder options

| Method | Description |
|---|---|
| `.plugin(plugin)` | **Required.** Owning plugin. |
| `.title(text)` | Anvil window title. |
| `.text(text)` | Pre-filled display name on the left slot item (uses PAPER if no `itemLeft` is set). |
| `.itemLeft(item)` | Item in the left input slot. |
| `.itemRight(item)` | Item in the right input slot. |
| `.itemOutput(item)` | Item in the output slot. |
| `.onClick(handler)` | **Required.** Sync click handler returning `List<ResponseAction>`. |
| `.onClickAsync(handler)` | Async click handler returning `CompletableFuture<List<ResponseAction>>`. |
| `.onClose(consumer)` | Called with a `StateSnapshot` when the GUI closes. |
| `.preventClose()` | Prevent manual closing. |
| `.interactableSlots(slots)` | Slot indices the player can click (default: none). |
| `.allowConcurrentClickHandlerExecution()` | Allow overlapping async handlers. |

### Slots

```java
AnvilGUI.Slot.INPUT_LEFT  // 0 — left input
AnvilGUI.Slot.INPUT_RIGHT // 1 — right input
AnvilGUI.Slot.OUTPUT      // 2 — output slot
```

### ResponseAction

```java
ResponseAction.close()                          // close the GUI
ResponseAction.run(runnable)                    // run arbitrary code
ResponseAction.replaceInputText("new text")     // replace the rename text
ResponseAction.updateTitle("New Title", true)   // update title, optionally preserving text
ResponseAction.openInventory(otherInventory)    // switch to another inventory
```

### StateSnapshot

Available in both `onClick` and `onClose`:

```java
state.text()        // current rename-field text
state.leftItem()    // ItemStack in left slot
state.rightItem()   // ItemStack in right slot
state.outputItem()  // ItemStack in output slot
state.player()      // the interacting Player
```

### Full example

```java
AnvilGUI.builder()
        .plugin(this)
        .title("Set Home Name")
        .text("home")
        .preventClose()
        .onClick((slot, state) -> {
            if (slot != AnvilGUI.Slot.OUTPUT) return List.of();
            String name = state.text().trim();
            if (name.isEmpty()) {
                return List.of(AnvilGUI.ResponseAction.replaceInputText("home"));
            }
            setHome(state.player(), name);
            state.player().sendMessage("§aHome '" + name + "' set!");
            return List.of(AnvilGUI.ResponseAction.close());
        })
        .onClose(state -> state.player().sendMessage("§7Cancelled."))
        .open(player);
```