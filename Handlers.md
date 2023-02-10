Let's talk about the library handlers. There're two handler types `BukkitConfigurationHandler` and `BungeeConfigurationHandler`, these handlers are same at their majory but they have some differences.

# How to use the XConfig handlers
`How to I can use a Configuration Handler?`

Creates an object type Handler. Bukkit Example:

```Java
@Override
public void onEnable() {
    // The constructor requires a ConfigurationHandler (Bukkit type) object.
    final ConfigurationHandler bukkitConfigurationHandler = XConfigBukkit.newConfigurationHandler(bukkitConfigurationManager);
}
```

Bungee Example:

```Java
@Override
public void onEnable() {
    // The constructor requires a ConfigurationHandler (Bungee type) object.
    final ConfigurationHandler bungeeConfigurationHandler = XConfigBungee.newConfigurationHandler(bungeeConfigurationManager);
}
```

With this class you can get multiple values from the configuration files and set objects at these files. Some methods that are available are these.

```Java
public interface ConfigurationHandler {
  /**
   * Set an object inside of file at the specified path.
   *
   * @param fileName Name of file.
   * @param toPath Path for the value.
   * @param value Value to set.
   */
  void write(String fileName, String path, Object value);
	
  /**
   * Returns a String from path requested.
   *
   * @param fileName Name of file.
   * @param path Path required.
   * @param colorize Do you want to colorize the text?
   * @return A string.
   */
  String text(String fileName, String path, boolean colorize);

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
}
```