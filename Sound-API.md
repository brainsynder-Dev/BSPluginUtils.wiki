### Creating a SafeSound

```java
// Primary name only
SafeSound click = SafeSound.of("UI_BUTTON_CLICK");

// Primary + fallback (for cross-version compatibility)
SafeSound ding = SafeSound.of("ENTITY_EXPERIENCE_ORB_PICKUP", "EXPERIENCE_ORB_PICKUP");

// Wrap a known Sound enum constant directly
SafeSound chest = SafeSound.of(Sound.BLOCK_CHEST_OPEN);

// Namespaced key format
SafeSound ambient = SafeSound.of("minecraft:block.note_block.harp");
```

### Playing

```java
// Play to a specific player at their location
ding.playTo(player, 1.0f, 1.0f);

// Play at a location for all nearby players
click.playAt(location, 0.8f, 1.2f);
```

### Checking availability

```java
if (ding.isAvailable()) {
    ding.playTo(player, 1.0f, 1.0f);
}

// Or resolve manually
Sound sound = ding.resolve(); // null if neither primary nor fallback exists
if (sound != null) {
    player.playSound(player.getLocation(), sound, 1.0f, 1.0f);
}
```

### Resolution order

1. Try primary name via `Sound.valueOf(name)` or `Registry.SOUNDS.get(key)` (if namespaced)
2. If not found, try fallback name
3. If neither found, log a fine-level message and return `null`

Results are cached per `(primary, fallback)` pair so repeated calls are free.

---

## SoundMaker

> **Deprecated.** `SoundMaker` is a compatibility enum that mapped 1.9+ sound names to their 1.8 equivalents. It is no longer maintained. Use `SafeSound` with a fallback name instead.

```java
// Old (deprecated)
SoundMaker.BLOCK_CHEST_OPEN.play(player, location);

// Replacement
SafeSound.of("BLOCK_CHEST_OPEN", "CHEST_OPEN").playAt(location, 1.0f, 1.0f);
```
