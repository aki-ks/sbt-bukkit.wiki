## Preparation
Before you can start a server, you need a craftbukkit or spigot jar file. SbtBukkit cannot distribute it for legal reasons.

If you don't have a craftbukkit or spigot jar, you can build it with the [BuildTool](https://www.spigotmc.org/wiki/buildtools/).
The buildtool publishes the jarfiles in your local maven repository. Those should be detected by SbtBukkit.

If you have a server jar file on your computer, you can tell SbtBukkit where it can be found.
``` sbt
serverApi := BukkitApi
craftbukkitJar := "/home/user/Downloads/craftbukkit-1.12.2.jar"
```
``` sbt
serverApi := SpigotApi
spigotJar := "/home/user/Downloads/spigot-1.12.2.jar"
```

If you publish your plugin on GitHub you might put these lines in an extra `.sbt` file and add it to the `.gitignore` file.

## Start Server
When executing `Bukkit/startServer`, SbtBukkit will package your plugin into the plugins folder of the configured server directory and start that server.

The server directory is set by the `serverDirectory` key:
``` sbt
Bukkit / serverDirectory := file("/home/user/Desktop/bukkit-server")
```

## Bukkit Bridge
The `Bukkit/startServer` command also installs a SbtBukkit plugin on your bukkit server. It provides an ingame command that recompiles your plugin and reloads the server.

A "bridge server" allows the plugin to communicate with sbt. It must be started before you launch your bukkit server.
Therefore execute in sbt's shell `bridge start`.

When you started the bridge server and then launched the bukkit server you're able to use the `/sbt recompile` command.

If you have a multi-project setup you can recompile one single plugin with `/sbt recompile [project-name]`.

## Start Server in external terminal
If you don't want to launch your server within sbt, you can package your plugin (`Bukkit/packagePlugin`) and then start the server as usual.

To use the sbt bukkit plugin, you must install it on your server by executing `Bukkit/installSbtBukkitPlugin`.

If you started the bridge server, the `/sbt recompile` command should now work.

If the bridge server did not start on the default port (40124) you must launch your server with the property `bridge.port=<server-port>`. When connecting to a remote sbt instance, use `bridge.host=<remote-address>`. You can set a default project for the recompile command with the argument `bridge.project=<project-name>`.

`java -Dbridge.port=40124 -Dbridge.host=127.0.0.1 -Dbridge.project=root -jar craftbukkit.jar`