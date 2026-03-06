## MemoryUnit

For human-readable byte-size formatting and conversion.
Constants: `BYTE`, `KILOBYTE`, `MEGABYTE`, `GIGABYTE`, `TERABYTE`, `PETABYTE`, `EXABYTE`.

### Formatting

```java
// Auto-pick the best unit for a byte count
String display = MemoryUnit.formatBest(1_572_864); // "1.5MB"

// Format with a specific unit
MemoryUnit.MEGABYTE.format(1_572_864); // "1.5MB"
MemoryUnit.KILOBYTE.format(1_572_864); // "1536KB"
MemoryUnit.BYTE.format(1_572_864);     // "1572864B"
```

### Converting

```java
// Bytes to a specific unit (integer division / floor)
long mb = MemoryUnit.MEGABYTE.convert(1_572_864); // 1
long kb = MemoryUnit.KILOBYTE.convert(1_572_864); // 1536

// Between units (floor)
long result = MemoryUnit.convert(1536, MemoryUnit.KILOBYTE, MemoryUnit.MEGABYTE); // 1

// Between units (exact double)
double exact = MemoryUnit.convertExact(1536, MemoryUnit.KILOBYTE, MemoryUnit.MEGABYTE); // 1.5

// To bytes
long bytes = MemoryUnit.toBytes(2, MemoryUnit.MEGABYTE); // 2097152
```

### Best-fit unit

```java
MemoryUnit best = MemoryUnit.bestFit(1_572_864); // MEGABYTE
```

### Stepping between units

```java
MemoryUnit.Scaled next = MemoryUnit.toNextUnit(1536, MemoryUnit.KILOBYTE);
// next.value() == 1.5, next.unit() == MEGABYTE
next.format(); // "1.5MB"

MemoryUnit.Scaled prev = MemoryUnit.toPreviousUnit(2, MemoryUnit.MEGABYTE);
// prev.value() == 2048.0, prev.unit() == KILOBYTE
prev.format(); // "2048KB"

// Navigate the chain
MemoryUnit.KILOBYTE.next();     // MEGABYTE
MemoryUnit.MEGABYTE.previous(); // KILOBYTE
```

### Instance methods

```java
MemoryUnit.MEGABYTE.getUnitSize(); // 1048576
MemoryUnit.MEGABYTE.getSuffix();   // "MB"
```

---

## PlayerProfileHelper

Helper for applying skins and capes to `PlayerProfile` objects, used for custom player-head items.

### Setting a skin

```java
// Skin from a textures.minecraft.net URL
PlayerProfile updated = PlayerProfileHelper.setSkin(profile, skinUrl);

// With explicit skin model
PlayerProfile updated = PlayerProfileHelper.setSkin(
        profile,
        "http://textures.minecraft.net/texture/abc123...",
        PlayerTextures.SkinModel.SLIM
);
```

> The URL must start with `http://textures.minecraft.net/texture/` — other URLs return the profile unchanged.

### Setting a cape

```java
PlayerProfile updated = PlayerProfileHelper.setCape(profile, capeUrl);
```

### Clearing textures

```java
PlayerProfile cleared = PlayerProfileHelper.clearTextures(profile);
```

### Typical use with ItemBuilder

```java
// Custom skull item
ItemStack head = ItemBuilder.playerSkull(
        "http://textures.minecraft.net/texture/abc123...")
        .withName("&bCool Head")
        .build();

// Or directly via handleMeta
builder.handleMeta(SkullMeta.class, meta -> {
    meta.setOwnerProfile(PlayerProfileHelper.setSkin(meta.getOwnerProfile(), textureUrl));
    return meta;
});
```

> `PlayerProfileHelper.setSkin` is called internally by `ItemBuilder.playerSkull(url)`,
> so you only need to use `PlayerProfileHelper` directly if you're working with<br>
> `SkullMeta` or `PlayerProfile` outside of `ItemBuilder`.
