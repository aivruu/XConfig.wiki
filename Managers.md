XConfig provides you two manager types `Bukkit & BungeeCord`. The managers allow you create and manage the configuration files for those platforms. Okay now.

# How to use XConfig managers 
`But how I can use someone?`

First you need create an object for the manager. Bukkit Example:

```Java
@Override
public void onEnable() {
    // The constructor requires a JavaPlugin instance.
    final ConfigurationManager bukkitConfigurationManager = XConfigBungee.newConfigurationManager(this);
}
```

Bungee Example:

```Java
@Override
public void onEnable() {
    // The constructor requires a Plugin instance.
    final ConfigurationManager bungeeConfigurationManager = XConfigBungee.newConfigurationManager(this);
}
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
}
```


