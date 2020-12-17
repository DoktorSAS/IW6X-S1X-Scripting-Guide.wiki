# IW6X Scripting Guide
[IW6X](https://xlabs.dev/) is a Call Of Duty Ghost client that lets you play with other users through servers managed by the community itself. This client allows you to make changes to the game and modes through the [Lua](https://www.lua.org/) programming language. 
This guide is intended to help you understand the basic mechanisms for scripting in Lua on [IW6X](https://xlabs.dev/).

# Notify
Notifications are in-game events called on certain occasions. Through lua we can determine what to do once we receive a notify. In fact we can capture these Notify and choose the operations to do.
### onPlayerSpawned
```Lua
function onPlayerSpawnedOnce( player ){
    ...
}

level:onnotify("spawned_player", onPlayerSpawned)
```




