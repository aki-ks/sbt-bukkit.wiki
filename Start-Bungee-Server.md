When executing `Bungee/startServer`, SbtBukkit will package your plugin into the plugins folder of the configured server directory and start that server.

The server directory is set by the `serverDirectory` key:
``` sbt
Bungee / serverDirectory := file("/home/user/Desktop/bungee-server")
```

## Start Server in external terminal
If you don't want to launch your server within sbt, you can package your plugin (`Bungee/packagePlugin`) and then start the server as usual.