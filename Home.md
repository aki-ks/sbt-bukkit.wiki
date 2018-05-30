SbtBukkit provides sbt support for building Bukkit, Spigot and Bungeecord plugins.

## Features
- Build Bukkit, Spigot and Bungeecord plugins with sbt
- Include dependencies in your plugin jar
- Define your plugin configuration (plugin.yml) in your sbt build definition
- Start a server with your plugin(s)
- Recompile your plugin and reload the server with an ingame command

## Installation
- Clone/download this repository
- run In this directory `sbt publish-local`, that will publish this plugin into your local ivy repository
- Add `addSbtPlugin("me.aki.sbt-bukkit" % "sbt-bukkit" % "latest.any")` to `project/plugins.sbt`
