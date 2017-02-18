Setup with Bukkit
=========

## Setup

In order to setup with Bukkit, you must first [install](https://github.com/Desetude/Modularity/wiki/Installation) Modularity into your project. After that, the same steps can be followed as those from the [basic setup](https://github.com/Desetude/Modularity/wiki/Basic-Setup) but now, an extra module can be used which adds extra functionality, the 'BukkitGuiceModule'. In order to add the module, you must create the ModuleLoader with the following:

```java
new ModuleLoader()
    .addInjectorModules(new BukkitGuiceModule(plugin))
    .load();
```

## Features of the Module
* Access to the Plugin instance through injection.
* If the module is an instance of Listener, it will automatically be registered.
* Access to the Server and PluginManager instance through injection.
* Access to the plugin's data directory by annotating a File with @DataDir and it being injected.