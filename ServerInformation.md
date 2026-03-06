## ServerInformation

Collects Java version, server type, Minecraft version, and mapping type at startup.
`PluginUtilities.initialize(plugin)` builds this automatically — access it via
`PluginUtilities.getServerInformation()`, or construct your own instance.

```java
ServerInformation info = PluginUtilities.getServerInformation();

info.getJavaVersion();       // "21"
info.getMinecraftVersion();  // "1.21.4"
info.getBukkitVersion();     // "1.21.4-R0.1-SNAPSHOT"
info.getRawVersion();        // full Bukkit.getVersion() string
info.getServerType();        // "Paper", "Spigot", etc.
info.getBuildVersion();      // build number (Paper) or raw prefix (Spigot)
info.isPaper();              // true on Paper, false on Spigot
info.isMojangMapped();       // true if server uses Mojang Mappings
```