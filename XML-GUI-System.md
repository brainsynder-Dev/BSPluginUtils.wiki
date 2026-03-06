# XML GUI System

---

## Setup

```java
public class MyPlugin extends JavaPlugin {
    private XmlGuiManager guiManager;
    private XmlGui mainMenu;
    private XmlGui shopGui;

    @Override
    public void onEnable() {
        guiManager = new XmlGuiManager(this);

        // 1 — register custom actions BEFORE compiling any GUI
        registerCustomActions();

        // 2 — register hardcoded defaults
        registerDefaults();

        // 3 — load from file (writes default on first run)
        loadGuis();
    }
}
```

---

## Registering defaults (fluent builder)

Use `XmlGuiDefinition.chest(title, rows)` for chest inventories or `XmlGuiDefinition.typed(title, InventoryType)` for other types.

```java
private void registerDefaults() {
    guiManager.registerDefault("main_menu",
            XmlGuiDefinition.chest("&6&lMain Menu", 3)
                    .define("filler",
                            ItemBuilder.of(Material.GRAY_STAINED_GLASS_PANE).withName(" "))
                    .define("shop-btn",
                            ItemBuilder.of(Material.EMERALD).withName("&a&lShop")
                                    .addLore("&7Click to open the shop"))
                    .define("exit-btn",
                            ItemBuilder.of(Material.BARRIER).withName("&c&lClose"))

                    // Slot ranges and comma lists are both supported
                    .slot("0-8,18-26").ref("filler").end()

                    // Reference an item + multiple actions
                    .slot("11").ref("shop-btn")
                            .action("sound", "UI_BUTTON_CLICK")
                            .action("open-gui", "shop")
                            .end()

                    // Inline item (no definition reference)
                    .slot("13")
                            .item(ItemBuilder.of(Material.PLAYER_HEAD).withName("&eYour Profile")
                                    .addLore("&7Name: &f{player}"))
                            .action("message", "&eYour name is: &f{player}")
                            .end()

                    .slot("15").ref("exit-btn")
                            .action("close")
                            .end()
                    .build());

    guiManager.registerDefault("shop",
            XmlGuiDefinition.chest("&2&lShop", 4)
                    .define("filler",
                            ItemBuilder.of(Material.BLACK_STAINED_GLASS_PANE).withName(" "))
                    .define("back",
                            ItemBuilder.of(Material.ARROW).withName("&7Back"))

                    .slot("0-8,27-35").ref("filler").end()

                    .slot("10")
                            .item(ItemBuilder.of(Material.DIAMOND_SWORD).withName("&bDiamond Sword")
                                    .addLore("&7Price: &a$500", "&eClick to purchase"))
                            .action("give", "DIAMOND_SWORD 1")
                            .action("message", "&aYou purchased a &bDiamond Sword&a!")
                            .end()

                    .slot("12")
                            .item(ItemBuilder.of(Material.GOLDEN_APPLE).withName("&6Golden Apple")
                                    .addLore("&7Price: &a$100", "&eClick to purchase"))
                            .action("give", "GOLDEN_APPLE 1")
                            .action("message", "&aYou purchased a &6Golden Apple&a!")
                            .end()

                    .slot("31").ref("back")
                            .action("open-gui", "main")
                            .end()
                    .build());

    // Typed inventory (non-chest)
    guiManager.registerDefault("confirm",
            XmlGuiDefinition.typed("&eAre you sure?", InventoryType.DROPPER)
                    .slot("0")
                            .item(ItemBuilder.of(Material.LIME_DYE).withName("&aConfirm"))
                            .action("console-command", "give {player} diamond 64")
                            .action("message", "&aDone! Enjoy your diamonds.")
                            .action("close")
                            .end()
                    .slot("2")
                            .item(ItemBuilder.of(Material.RED_DYE).withName("&cCancel"))
                            .action("message", "&cCancelled.")
                            .action("close")
                            .end()
                    .build());
}
```

---

## Loading GUIs

```java
private void loadGuis() {
    File dir = new File(getDataFolder(), "guis");

    // Reads the file if it exists; writes the registered default then uses it if not.
    mainMenu = guiManager.loadOrSaveDefault("main_menu", new File(dir, "main_menu.xml"));
    shopGui  = guiManager.loadOrSaveDefault("shop",      new File(dir, "shop.xml"));
    confirmGui = guiManager.loadOrSaveDefault("confirm", new File(dir, "confirm.xml"));
}
```

| Method | When to use |
|---|---|
| `loadOrSaveDefault(id, file)` | Primary `onEnable` method — writes default on first run |
| `load(file)` | Load any XML file with no registered default required |
| `reload(file)` | Re-read a file mid-session (e.g. after `/reload`) |
| `saveDefault(id, file)` | Overwrite an existing file with the hardcoded default |

---

## Opening a GUI

```java
mainMenu.open(player);
```

---

## Slot expressions

| Expression | Slots covered |
|---|---|
| `"13"` | Slot 13 only |
| `"0-8"` | Slots 0 through 8 inclusive |
| `"10,12,14"` | Slots 10, 12, and 14 |
| `"0-8,18-26"` | Border rows of a 3-row chest |

---

## Built-in actions

| Type | XML | Notes |
|---|---|---|
| `message` | `<action type="message">&aHello, {player}!</action>` | Supports `{player}` and `{displayname}` |
| `close` | `<action type="close"/>` | Closes the player's inventory |
| `command` | `<action type="command">/spawn</action>` | Runs as the player; leading `/` optional |
| `console-command` | `<action type="console-command">give {player} diamond 1</action>` | Runs as console |
| `give` (material) | `<action type="give">DIAMOND 5</action>` | `MATERIAL amount` in text |
| `give` (registry) | `<action type="give" item="myplugin:sword" amount="1"/>` | Looks up `ItemRegistry` key |

---

## Custom actions

Register custom actions **before** compiling any GUI (step 1 in `onEnable`).

```java
private void registerCustomActions() {
    // <action type="sound">ENTITY_EXPERIENCE_ORB_PICKUP</action>
    XmlActionRegistry.register("sound", def -> event -> {
        event.setCancelled(true);
        if (event.getWhoClicked() instanceof Player player) {
            try {
                Sound sound = Sound.valueOf(def.getText().toUpperCase());
                player.playSound(player.getLocation(), sound, 1f, 1f);
            } catch (IllegalArgumentException ignored) {}
        }
    });

    // <action type="open-gui">shop</action>
    XmlActionRegistry.register("open-gui", def -> event -> {
        event.setCancelled(true);
        if (event.getWhoClicked() instanceof Player player) {
            switch (def.getText().trim()) {
                case "main"    -> mainMenu.open(player);
                case "shop"    -> shopGui.open(player);
                case "confirm" -> confirmGui.open(player);
                default        -> player.sendMessage("Unknown GUI: " + def.getText());
            }
        }
    });

    // <action type="teleport" world="world" x="0" y="64" z="0"/>
    XmlActionRegistry.register("teleport", def -> event -> {
        event.setCancelled(true);
        if (event.getWhoClicked() instanceof Player player) {
            World world = Bukkit.getWorld(def.getAttribute("world"));
            if (world != null) {
                player.teleport(new Location(world,
                        Double.parseDouble(def.getAttribute("x")),
                        Double.parseDouble(def.getAttribute("y")),
                        Double.parseDouble(def.getAttribute("z"))));
            }
        }
    });
}
```

`def` is an `XmlActionDefinition` with:
- `def.getText()` — the element's text content
- `def.getAttribute("key")` — returns the attribute value, or `""` if absent
- `def.getType()` — the `type` attribute

---

## Runtime reload

```java
// Re-read all GUI files without restarting the server
mainMenu  = guiManager.reload(new File(getDataFolder(), "guis/main_menu.xml"));
shopGui   = guiManager.reload(new File(getDataFolder(), "guis/shop.xml"));
confirmGui = guiManager.reload(new File(getDataFolder(), "guis/confirm.xml"));
```

---

## XML schema

The XML files written to disk by `loadOrSaveDefault` / `saveDefault` use this format:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<gui title="&6&lMain Menu" rows="3">         <!-- or inventory-type="DROPPER" -->

  <definitions>
    <item id="filler" material="GRAY_STAINED_GLASS_PANE" name=" "/>
    <item id="shop-btn" material="EMERALD" name="&a&lShop">
      <lore>
        <line>&7Click to open the shop</line>
      </lore>
    </item>
  </definitions>

  <slots>
    <!-- Range notation fills the border of a 3-row chest -->
    <slot index="0-8,18-26" item="filler"/>

    <!-- Reference + multiple actions -->
    <slot index="11" item="shop-btn">
      <actions>
        <action type="sound">UI_BUTTON_CLICK</action>
        <action type="open-gui">shop</action>
      </actions>
    </slot>

    <!-- Inline item definition directly on the slot -->
    <slot index="13" material="PLAYER_HEAD" name="&eYour Profile">
      <lore>
        <line>&7Name: &f{player}</line>
      </lore>
      <actions>
        <action type="message">&eYour name is: &f{player}</action>
      </actions>
    </slot>

    <!-- Attribute-based action (teleport) -->
    <slot index="4" material="COMPASS" name="&bWarp">
      <actions>
        <action type="teleport" world="world" x="0" y="64" z="0"/>
      </actions>
    </slot>
  </slots>

</gui>
```

### `<gui>` attributes

| Attribute | Description |
|---|---|
| `title` | Inventory title; supports `&` color codes and hex (`&#RRGGBB`) |
| `rows` | Number of rows for a chest (1–6) |
| `inventory-type` | Any Bukkit `InventoryType` name; takes priority over `rows` |

### `<item>` (inside `<definitions>`)

| Attribute | Description |
|---|---|
| `id` | Reference name used in `<slot index="..." item="id"/>` |
| `material` | Bukkit `Material` name |
| `amount` | Stack size (default `1`) |
| `name` | Display name |
| `unbreakable` | `true` / `false` |
| `skull-texture` | URL from `textures.minecraft.net` (PLAYER_HEAD only) |

Child elements on both `<item>` definitions and inline slot items:

```xml
<lore>
  <line>&7First line</line>
  <line>&7Second line</line>
</lore>

<flags>
  <flag>HIDE_ENCHANTS</flag>
  <flag>HIDE_ATTRIBUTES</flag>
</flags>

<enchants>
  <enchant>SHARPNESS:5</enchant>
</enchants>

<attributes>
  <attribute attribute="minecraft:generic_attack_damage"
             amount="8.0" operation="ADD_NUMBER" slot="HAND"/>
</attributes>

<persistent-data-list>
  <persistent-data key="myplugin:owner"       type="STRING">Player123</persistent-data>
  <persistent-data key="myplugin:is_active"   type="BOOLEAN">true</persistent-data>
  <persistent-data key="myplugin:power_level" type="INT">42</persistent-data>
  <persistent-data key="myplugin:small_byte"  type="BYTE">7</persistent-data>
  <persistent-data key="myplugin:ratio"       type="DOUBLE">0.75</persistent-data>
  <persistent-data key="myplugin:speed"       type="FLOAT">1.5</persistent-data>
  <persistent-data key="myplugin:big_num"     type="LONG">1234567890123</persistent-data>
  <persistent-data key="myplugin:short_val"   type="SHORT">123</persistent-data>
</persistent-data-list>

<nbt-json>{"CustomModelData":99}</nbt-json>
```

---

## Error handling

`load`, `loadOrSaveDefault`, and `reload` all throw `RuntimeException` wrapping any I/O or XML error. The underlying cause is an `XmlValidationException` for malformed XML, or an `IOException` for unreadable files:

```java
try {
    mainMenu = guiManager.loadOrSaveDefault("main_menu", new File(dir, "main_menu.xml"));
} catch (RuntimeException runtimeException) {
    Throwable cause = runtimeException.getCause();
    if (cause instanceof XmlValidationException xmlException) {
        // File was readable but the XML was invalid or contained a bad value
        getLogger().severe("Bad GUI XML: " + xmlException.getMessage());
    } else if (cause instanceof IOException ioException) {
        // File could not be opened or read
        getLogger().severe("Missing GUI file: " + ioException.getMessage());
    } else {
        getLogger().severe("Failed to load GUI: " + runtimeException.getMessage());
    }
}
```