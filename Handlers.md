Let's talk about the library handlers. These are called as `ConfigurationHandler`, it allows you get multiple values from your configuration files.

# How to use the XConfig handlers
`How to I can use a Configuration Handler?`

Creates an object type Handler. Like this:
```Java
@Override
public void onEnable() {
    // The constructor requires a ConfigurationManager instance object.
    ConfigurationHandler handler = SimpleConfigurationHandler.register(configurationManager);
}
```

Also, you can get the current handler instance using the singleton method.
```Java
final ConfigurationHandler singleton = SimpleConfigurationHandler.get();
```

For unregister the handler instance you can use the method.
```Java
handler = SimpleConfigurationHandler.unregister();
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