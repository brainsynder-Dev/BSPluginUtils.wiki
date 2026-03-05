## ItemBuilder

Fluent builder for `ItemStack`. Supports standard item properties plus the 1.21.6+ data component API.

### Creating a builder

```java
ItemBuilder.of(Material.DIAMOND)          // amount = 1
ItemBuilder.of(Material.DIAMOND, 5)       // explicit amount
ItemBuilder.of(existingItemStack)         // wrap an existing stack
ItemBuilder.playerSkull(textureUrl)       // PLAYER_HEAD with skin
```

### Standard properties

```java
ItemBuilder.of(Material.DIAMOND_SWORD)
        .withName("&bSharp Blade")
        .addLore("&7A very sharp sword", "&eRare drop")
        .withLore(List.of("&7Replace entire lore"))
        .removeLore("&7A very sharp sword")
        .clearLore()
        .withEnchant(Enchantment.SHARPNESS, 5)
        .removeEnchant(Enchantment.SHARPNESS)
        .withFlag(ItemFlag.HIDE_ENCHANTS)
        .removeFlag(ItemFlag.HIDE_ENCHANTS)
        .setUnbreakable(true)
        .withCustomModelData(99)           // legacy integer CMD
        .setHideTooltip(false)
        .withMaxStackSize(16)              // custom max stack (1–99)
        .withEnchantable(20)              // enchantability override
        .clearEnchantable()               // restore default
        .build();
```

### Custom skull

```java
ItemStack skull = ItemBuilder.playerSkull("http://textures.minecraft.net/texture/abc123...")
        .withName("&bCool Head")
        .build();
```

### Handling typed meta

```java
builder.handleMeta(SkullMeta.class, meta -> {
    meta.setOwnerProfile(profile);
    return meta;
});
```

### 1.21.6+ Data component API

Each `withXxx` component method takes a `Consumer` that configures the component. A matching `clearXxx` method removes the component entirely.

#### CustomModelData (extended)

```java
builder.withCustomModelDataComponent(cmd -> {
    cmd.setFloats(List.of(1.0f, 2.5f));
    cmd.setFlags(List.of(true, false));
    cmd.setColors(List.of(Color.fromRGB(255, 0, 0)));
    cmd.setStrings(List.of("variant_a"));
});
```

#### Food

```java
builder.withFood(food -> {
    food.setNutrition(4);
    food.setSaturation(0.3f);
    food.setCanAlwaysEat(true);
});
builder.clearFood();
```

#### Tool

```java
builder.withTool(tool -> {
    tool.setDefaultMiningSpeed(1.5f);
    tool.setDamagePerBlock(1);
});
builder.clearTool();
```

#### Weapon

```java
builder.withWeapon(weapon -> {
    weapon.setItemDamagePerAttack(1);
    weapon.setDisableBlockingForSeconds(0.4f);
});
builder.clearWeapon();
```

#### Equippable (wearable in armor slot)

```java
builder.withEquippable(equip -> {
    equip.setSlot(EquipmentSlot.HEAD);
});
builder.clearEquippable();
```

#### Consumable

```java
builder.withConsumable(consumable -> {
    consumable.setConsumeSeconds(2.0f);
    consumable.setAnimation(ConsumableComponent.Animation.DRINK);
});
builder.clearConsumable();
```

#### Shield (blocks attacks)

```java
builder.withBlocksAttacks(shield -> {
    shield.setBlockDelaySeconds(0.0f);
    shield.setDisableCooldownSeconds(1.0f);
});
builder.clearBlocksAttacks();
```

#### Use cooldown

```java
builder.withUseCooldown(cd -> {
    cd.setCooldownSeconds(1.5f);
    cd.setCooldownGroup(new NamespacedKey("myplugin", "special_item"));
});
builder.clearUseCooldown();
```

#### Tooltip style

```java
builder.withTooltipStyle(new NamespacedKey("myplugin", "custom_tooltip"));
```

#### Jukebox playable

```java
builder.withJukeboxPlayable(jukebox -> {
    jukebox.setSongKey(new NamespacedKey("minecraft", "music_disc.13"));
});
builder.clearJukeboxPlayable();
```

### Utility methods

```java
ItemBuilder.isAir(material);   // true for AIR variants
ItemBuilder.isAir(itemStack);  // true for null or AIR
builder.getName();             // display name or formatted material name
builder.getEnchantments();     // Map<Enchantment, Integer>
builder.getFlags();            // Set<ItemFlag>
builder.isUnbreakable();
builder.toTag();               // serialize to StorageTagCompound (NBT)
ItemBuilder.of(tag);           // deserialize from StorageTagCompound
```