XConfig provides you two manager types `Bukkit & BungeeCord`. The managers allow you create and manage the configuration files for those platforms. Okay now.

# How to use XConfig managers 
`But how I can use someone?`

First you need create an object for the manager. Bukkit Example:

```Java
@Override
public void onEnable() {
    // The constructor requires a JavaPlugin instance.
    BukkitConfigurationModel bukkitConfigurationManager = XConfigBungee.manager(this);
}
```

Bungee Example:

```Java
@Override
public void onEnable() {
    // The constructor requires a Plugin instance.
    BungeeConfigurationModel bungeeConfigurationManager = XConfigBungee.manager(this);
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
    //     folderName -> Name of the folder for the files, if you won't a folder just let empty the first parameter.
    //     fileName/files -> Name of file/files to create/load.
    configurationManager.build("", "config.yml");

    // Creates and loads one or more custom files. This files are not resources (are not inside of plugin jar).
    // Parameters:
    //     folderName -> Name of the folder for the files, if you won't a folder just let empty the first parameter.
    //     fileName/files -> Name of file/files to create/load.
    configurationManager.buildCustom("data", "players_data.yml");

    // Reloads a file.
    // Parameters:
    //     folderName -> Name of the folder for the file, if you won't a folder just let empty the first parameter.
    //     fileName -> Name of file to reload.
    configurationManager.reload("", "config.yml");

    // Saves a file.
    // Parameters:
    //     folderName -> Name of the folder for the file, if you won't a folder just let empty the first parameter.
    //     fileName -> Name of file to save.
    configurationManager.save("", "config.yml");

    // Deletes a file.
    // Parameters:
    //     folderName -> Name of the folder for the file, if you won't a folder just let empty the first parameter.
    //     fileName/files -> Name of file/files to delete.
    configurationManager.delete("languages", "messages_en.yml");

    // Returns a FileConfiguration object from the file specified.
    // Parameters:
    //     folderName -> Name of the folder for the file, if you won't a folder just let empty the first parameter.
    //     fileName-> Name of file to get.
    configurationManager.file("languages", "messages_en.yml");
    
    // Checks if the file specified exists or not.
    // Parameters:
    //     folderName -> Name of the folder of file, if the file doesn't have a folder, let empty this parameter.
    //     fileNameName of file to check.
    configurationManager.isCreated("data", "players_data.yml");
}
```


