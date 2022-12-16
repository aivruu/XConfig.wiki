Let's talk about the library handlers. There're two handler types `BukkitConfigurationHandler` and `BungeeConfigurationHandler`, these handlers are same at their majory but they have some differences.

# How to use the XConfig handlers
`How to I can use a Configuration Handler?`

Creates an object type Handler. Bukkit Example:

```Java
@Override
public void onEnable() {
    // The constructor requires a BukkitConfigurationHandler object.
    BukkitConfigurationHandler bukkitConfigurationHandler = XConfigBukkit.handler(bukkitConfigurationManager);
}
```

Bungee Example:

```Java
@Override
public void onEnable() {
    // The constructor requires a BungeeConfigurationHandler object.
    BungeeConfigurationHandler bungeeConfigurationHandler = XConfigBungee.handler(bungeeConfigurationManager);
}
```

With this class you can get multiple values from the configuration files and set objects at these files. Some methods that are available.

```Java
// The BungeeConfigurationHandler interface has the same methods and someone's more.

/**
 * Set an object inside of file at the specified path.
 *
 * @param folderName Name of the folder of file (let empty if the file doesn't have folder).
 * @param fileName Name of file.
 * @param toPath Path for the value.
 * @param object Object/Value to set.
 */
void write(String fileName, String toPath, Object object);
	
/**
 * Returns a String from path requested.
 *
 * @param folderName Name of the folder of file (let empty if the file doesn't have folder).
 * @param fileName Name of file.
 * @param path Path required.
 * @param colorize Do you want to colorize the text?
 * @return A string.
 */
String text(String folderName, String fileName, String path, boolean colorize);

/**
 * Returns a number.
 *
 * @param folderName Name of the folder of file (let empty if the file doesn't have folder).
 * @param fileName Name of file.
 * @param path Path required.
 * @return A number
 */
int number(String folderName, String fileName, String path);

/**
 * Returns a boolean.
 *
 * @param folderName Name of the folder of file (let empty if the file doesn't have folder).
 * @param fileName Name of file.
 * @param path Path required.
 * @return A boolean value.
 */
boolean condition(String folderName, String fileName, String path);
```