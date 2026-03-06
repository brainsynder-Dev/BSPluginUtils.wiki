## ServerVersion

Represents a specific Minecraft server version as a `(major, minor, patch)` triple.

### Getting the current version

```java
ServerVersion current = ServerVersion.getVersion();
```

### Pre-defined constants

```java
ServerVersion.v1_21       // 1.21.0
ServerVersion.v1_21_1     // 1.21.1
ServerVersion.v1_21_2     // 1.21.2
ServerVersion.v1_21_3
ServerVersion.v1_21_4
ServerVersion.v1_21_5
ServerVersion.v1_21_6
// ... up to v1_21_11 and v26_1
```

### Comparing versions

```java
ServerVersion current = ServerVersion.getVersion();

current.isEqualOrNewer(ServerVersion.v1_21_4);   // current >= 1.21.4
current.isStrictlyNewer(ServerVersion.v1_21_4);  // current > 1.21.4
current.isEqualOrOlder(ServerVersion.v1_21_4);   // current <= 1.21.4
current.isStrictlyOlder(ServerVersion.v1_21_4);  // current < 1.21.4
current.isSameVersion(ServerVersion.v1_21_4);    // current == 1.21.4 exactly
```

### Version information

```java
current.getVersionName();      // "v1_21_4"
current.getVersionNumbers();   // Triple<Integer,Integer,Integer>(1, 21, 4)
current.getSpigotNMS();        // "v1_21_R3" (Spigot NMS package segment)
```

### Constructing from a triple

```java
ServerVersion ver = ServerVersion.of(Triple.of(1, 21, 4));
```

---

## VersionLimit

A runtime annotation that declares the minimum and/or maximum server version an element supports.

```java
@VersionLimit(min = {1, 21, 0})               // 1.21.0 and newer
@VersionLimit(max = {1, 21, 4})               // 1.21.4 and older
@VersionLimit(min = {1, 19, 0}, max = {1, 21, 4}) // 1.19 through 1.21.4
public class SomeFeature { ... }
```

Can be placed on classes, methods, fields, and constructors.
Omitting `min` defaults to `{1,0,0}` (no lower bound).
Omitting `max` defaults to `{999,999,999}` (no upper bound).

---

## VersionCompatibility

Checks `@VersionLimit` annotations at runtime against the current server version.

### Checking a class, method, or field

```java
boolean ok = VersionCompatibility.isCompatible(SomeFeature.class);

Method m = SomeFeature.class.getDeclaredMethod("doThing");
boolean mOk = VersionCompatibility.isCompatible(m);
```

### Checking an enum constant

```java
boolean ok = VersionCompatibility.isCompatible(MyEnum.SOME_CONSTANT);
```

### Filtering enum constants

```java
// Returns only the constants whose @VersionLimit is satisfied on this server
MyEnum[] valid = VersionCompatibility.getCompatibleValues(MyEnum.class);

// Optional wrapper for a single constant
Optional<MyEnum> opt = VersionCompatibility.getIfCompatible(MyEnum.SOME_CONSTANT);
```

### Practical pattern

```java
public enum SpecialEffect {
    CLASSIC,

    @VersionLimit(min = {1, 21, 4})
    NEW_SHINY_EFFECT,

    @VersionLimit(max = {1, 21, 3})
    LEGACY_EFFECT
}

// At runtime — only get the effects that work on this server
SpecialEffect[] usable = VersionCompatibility.getCompatibleValues(SpecialEffect.class);
```