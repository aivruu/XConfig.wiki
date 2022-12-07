Let's talk about the library handlers. There're two handler types `BukkitConfigurationHandler` and `BungeeConfigurationHandler`, these handlers are same at their majory but they have some differences.

# How to use the XConfig handlers
`How to I can use a Configuration Handler?`

Creates an object type Handler. Bukkit Example:

```Java
@Override
public void onEnable() {
    // The constructor requires a BukkitConfigurationHandler object and a Logger object.
    BukkitConfigurationHandler bukkitConfigurationHandler = XTools.bukkitHandler(bukkitConfigurationManager, getServer.getLogger());
}
```

Bungee Example:

```Java
@Override
public void onEnable() {
    // The constructor requires a BungeeConfigurationHandler object and a Logger object.
    BungeeConfigurationHandler bungeeConfigurationHandler = XTools.bukkitHandler(bukkitConfigurationManager, getServer.getLogger());
}
```

With this class you can get multiple values from the configuration files and set objects at these files. Some methods that are available.

```Java
// The BungeeConfigurationHandler interface has the same methods and someone's more.

/**
 * Set an object inside of file at the specified path.
 *
 * @param fileName Name of file.
 * @param toPath Path for the value.
 * @param object Object/Value to set.
 */
void write(String fileName, String toPath, Object object);
	
/**
 * Returns a String from path requested.
 *
 * @param fileName Name of file.
 * @param path Path required.
 * @return A string.
 */
String text(String fileName, String path);

/**
 * Returns a number.
 *
 * @param fileName Name of file.
 * @param path Path required.
 * @return A number
 */
int number(String fileName, String path);

/**
 * Returns a boolean.
 *
 * @param fileName Name of file.
 * @param path Path required.
 * @return A boolean value.
 */
boolean condition(String fileName, String path);
```