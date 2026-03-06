## Quick spawn

```java
// One-liner convenience
ParticleUtils.spawn(config, world, location);

// Manual
ParticleRequest request = config.toRequest(world, location);
request.spawn();
```

---

## Building a config in code

`ParticleConfig` is a record — use the constructor directly or load from XML.

```java
ParticleConfig flame = new ParticleConfig(
        ParticleTypeWrapper.named("FLAME"),
        20,      // count
        0.3,     // offsetX
        0.3,     // offsetY
        0.3,     // offsetZ
        0.05,    // extra (speed)
        false,   // force (bypass view distance)
        null     // payload (none)
);

flame.toRequest(player.getWorld(), player.getLocation()).spawn();
```

### With a fallback particle

```java
ParticleTypeWrapper handle = ParticleTypeWrapper.named(
        "DUST",
        ParticleTypeWrapper.named("REDSTONE") // fallback for older versions
);
```

---

## Payloads

Payloads carry particle-specific data (dust colour, block data, vibration target, etc.).
Pass a payload as the last argument of `ParticleConfig`.

| Payload class | Particle(s) | Key fields |
|---|---|---|
| `ParticlePayload.None` | Any (no data) | — |
| `ParticlePayload.Dust` | `DUST` | `color`, `size` |
| `ParticlePayload.DustTransition` | `DUST_COLOR_TRANSITION` | `fromColor`, `toColor`, `size` |
| `ParticlePayload.Block` | `BLOCK`, `FALLING_DUST` | `blockData` |
| `ParticlePayload.ColorOnly` | `ENTITY_EFFECT`, `FLASH` | `color` |
| `ParticlePayload.Spell` | `EFFECT`, `INSTANT_EFFECT` | `color`, `power` |
| `ParticlePayload.VibrationRelative` | `VIBRATION` | `offsetX/Y/Z`, `arrivalTicks` |
| `ParticlePayload.TrailRelative` | `TRAIL` | `offsetX/Y/Z`, `color`, `durationTicks` |

```java
// Dust (coloured)
ParticlePayload dust = new ParticlePayload.Dust(Color.fromRGB(255, 136, 0), 1.5f);

// Dust transition (colour morph)
ParticlePayload transition = new ParticlePayload.DustTransition(
        Color.fromRGB(255, 0, 0), Color.fromRGB(0, 0, 255), 1.0f);

// Block crumble
ParticlePayload block = new ParticlePayload.Block(
        Bukkit.createBlockData(Material.STONE));

// Spell
ParticlePayload spell = new ParticlePayload.Spell(Color.fromRGB(85, 255, 170), 0.5f);

// Vibration (relative target)
ParticlePayload vibration = new ParticlePayload.VibrationRelative(0, 2, 0, 20);

// Trail
ParticlePayload trail = new ParticlePayload.TrailRelative(0, 0.5, 0,
        Color.fromRGB(51, 204, 255), 40);
```

---

## XML format

### Single particle

```xml
<particle type="DUST" count="20" offsetX="0.3" offsetY="0.3" offsetZ="0.3"
          extra="0.0" force="false">
    <dust color="#FF8800" size="1.5"/>
</particle>
```

### Particle list

```xml
<particles>
    <particle type="FLAME" count="10" offsetX="0.2" offsetY="0.2" offsetZ="0.2"
              extra="0.05" force="false"/>

    <particle type="DUST_COLOR_TRANSITION" count="5" offsetX="0" offsetY="0" offsetZ="0"
              extra="0.0" force="false">
        <dust-transition from="#FF0000" to="#0000FF" size="1.0"/>
    </particle>
</particles>
```

### Payload child elements

```xml
<!-- None (no child element needed) -->

<!-- Dust -->
<dust color="#FF8800" size="1.5"/>
<dust color="255,136,0" size="1.0"/>   <!-- R,G,B format also accepted -->

<!-- Dust transition -->
<dust-transition from="#FF0000" to="#0000FF" size="1.0"/>

<!-- Block data -->
<block data="minecraft:oak_log[axis=y]"/>

<!-- Color-only (ENTITY_EFFECT etc.) -->
<color value="#33CCFF"/>

<!-- Spell -->
<spell color="#55FFAA" power="0.25"/>

<!-- Vibration (relative target) -->
<vibration offsetX="0" offsetY="2" offsetZ="0" arrival="20"/>

<!-- Trail (relative target) -->
<trail offsetX="0" offsetY="0.5" offsetZ="0" color="#33CCFF" duration="40"/>
```

### `<particle>` attributes

| Attribute | Default | Description |
|---|---|---|
| `type` | **required** | Bukkit `Particle` name (e.g. `FLAME`, `DUST`) |
| `fallback` | — | Alternative particle if `type` doesn't exist on this server |
| `count` | `1` | Number of particles |
| `offsetX/Y/Z` | `0.0` | Random spread radius per axis |
| `extra` | `0.0` | Speed / extra parameter |
| `force` | `false` | Bypass view-distance limit |

---

## Loading and saving XML

```java
// Load single config
ParticleConfig config = ParticleUtils.loadConfig(Path.of("particles/flame.xml"));

// Load list
List<ParticleConfig> list = ParticleUtils.loadConfigList(Path.of("particles/effects.xml"));

// Save single
ParticleUtils.saveConfig(config, Path.of("particles/flame.xml"));

// Save list
ParticleUtils.saveConfigList(list, Path.of("particles/effects.xml"));

// Serialize to string (no file)
String xml = ParticleUtils.toXmlString(config);
String xmlList = ParticleUtils.toXmlString(list);
```

All load methods declare `throws IOException, XmlValidationException`. Catch them to handle bad files gracefully:

```java
try {
    ParticleConfig config = ParticleUtils.loadConfig(Path.of("particles/flame.xml"));
} catch (IOException ioException) {
    // File could not be opened or read
    getLogger().severe("Missing particle file: " + ioException.getMessage());
} catch (XmlValidationException xmlException) {
    // File was readable but the XML was invalid or malformed
    getLogger().severe("Bad particle XML: " + xmlException.getMessage());
}
```
