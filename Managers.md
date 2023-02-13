XConfig provides you two manager types `Bukkit & BungeeCord`. The managers allow you create and manage the configuration files for those platforms. Okay now.

# How to use XConfig managers 
`But how I can use someone?`

First you need create an object for the manager. Like this:

```Java
@Override
public void onEnable() {
  // For Bukkit platforms the constructor requires a JavaPlugin instance.
  final ConfigurationManager bukkitConfigurationManager = SimpleConfigurationManager.register(javaPlugin);
  // For Bukkit platforms the constructor requires a Plugininstance.
  final ConfigurationManager bungeeConfigurationManager = SimpleConfigurationManager.register(plugin);
}
```

Also, you can get the current manager instance using the singleton method.
```Java
final ConfigurationManager manager = SimpleConfigurationManager.get();
```

For unregister the manager instance you can use the method.
```Java
manager = SimpleConfigurationManager.unregister();
```

Perfect, now, how to I can create a file? Or how to I can reload it?

The `Manager` interface provides some basic methods for the files.

Well, let's to see how to reload and do more with the Manager. This is the same for Bukkit and Bungee.

```Java
@Override
public void onEnable() {
  // Creates and loads one or more files. Includes normal and custom files.
  // Parameters:
  //   folderName -> Name of the folder for the files, if you won't a folder just let empty the first parameter.
  //   fileName/files -> Name of file/files to create/load.
  //   custom -> Specify if the file(s) to create will be custom or normal.   
  configurationManager.build("", "config.yml");

  // Reloads a file.
  // Parameters:
  //   fileName/files -> Name of file/files to reload.
  configurationManager.reload("config.yml");

  // Saves a file.
  // Parameters:
  //   fileName/files -> Name of file/files to save.
  configurationManager.save("config.yml");

  // Deletes a file.
  // Parameters:
  //   fileName/files -> Name of file/files to delete.
  configurationManager.delete("messages_en.yml");

  // Returns a `FileConfiguration` or `Configuration` object (depends on the adapt used) from the file specified.
  // Parameters:  
  //   fileName -> Name of file to get.
  final Configuration messages = configurationManager.get("messages_en.yml");

  // Returns a List of `FileConfiguration`/`Configuration` objects (depends on the adapt used) requested.
  // Parameters:
  //   files -> Name of the files to get.
  final List<FileConfiguration> configurations = configurationManager.get("config.yml", "messages.yml", "spawn.yml");

  // Returns the `YamlFile` object for that file.
  // Parameters:
  //   fileName -> Name of file to get.
  final YamlFile yamlFile = configurationManager.getYaml("config.yml");

  // Returns a List of `YamlFile` objects requested.
  // Parameters:
  //   files -> Name of the files to get.
  final List<YamlFile> yamlFiles = configurationManager.getYaml("config.yml", "messages.yml", "spawn.yml");
}
```


