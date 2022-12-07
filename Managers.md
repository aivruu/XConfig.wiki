XConfig provides you two manager types `Bukkit & BungeeCord`. The managers allow you create and manage the configuration files for those platforms. Okay now.

Also is the `XTools` interface, that interface allows you return an instance of the library objects, managers and handlers.

# How to use XConfig managers 
`But how I can use someone?`

First you need create an object for the manager. Bukkit Example:

```Java
@Override
public void onEnable() {
    // The constructor requires a JavaPlugin instance and a Logger object.
    BukkitConfigurationModel bukkitConfigurationManager = XTools.bukkitManager(this, getServer().getLogger());
}
```

Bungee Example:

```Java
@Override
public void onEnable() {
    // The constructor requires a Plugin instance and a Logger object.
    BungeeConfigurationModel bungeeConfigurationManager = XTools.bungeeManager(this, ProxyServer.getInstance().getLogger());
}
```

Perfect, now, how to I can create a file? Or how to I can reload it?

The `Manager` interface provides some basic methods for the files.

Well, let's to see how to reload and do more with the Manager. This is the same for Bukkit and Bungee.

```Java
@Override
public void onEnable() {
    // Creates and loads one or more files.
    // Parameters:
    //     folderName -> Name of the folder for the files.
    //     fileName/files -> Name of file/files to create/load.
    configurationManager.build("", "config.yml");

    // Reloads a file.
    // Parameters:
    //     fileName -> Name of file to reload.
    configurationManager.reload("config.yml");

    // Saves a file.
    // Parameters:
    //     fileName -> Name of file to save.
    configurationManager.save("config.yml");

    // Deletes a file.
    // Parameters:
    //     fileName/files -> Name of file/files to delete.
    configurationManager.delete("config.yml");

    // Returns a FileConfiguration object from the file specified.
    // Parameters:
    //     fileName-> Name of file to get.
    configurationManager.file("config.yml");
}
```


