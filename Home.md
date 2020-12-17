# IW6X Scripting Guide
[IW6X](https://xlabs.dev/) is a Call Of Duty Ghost client that lets you play with other users through servers managed by the community itself. This client allows you to make changes to the game and modes through the [Lua](https://www.lua.org/) programming language. 
This guide is intended to help you understand the basic mechanisms for scripting in Lua on [IW6X](https://xlabs.dev/).

# Notify
Notifications are in-game events called on certain occasions. Through lua we can determine what to do once we receive a notify. In fact we can capture these Notify and choose the operations to do.
IW6X provides two functions for notifications, one is used to call it every time the event is captured ( `level:onnotify("event", function)` ) and another is used once, the first time the event occurs ( `level:onnotifyonce("event",function)` ).
* level:onnotify("event", function)
* level:onnotifyonce("event",function)
### onPlayerSpawned
##### Once
```Lua
function onPlayerSpawnedOnce( player )
    ...
end

level:onnotifyonce("spawned_player", onPlayerSpawnedOnce)
```
##### Not Once
```Lua
function onPlayerSpawned( player )
    ...
end

level:onnotify("spawned_player", onPlayerSpawned)
```
# Functions
Functions represent the operations that need to be performed. Calling a function allows you to perform as many operations as you deem necessary with a single call. [Functions in lua](https://www.lua.org/pil/5.html) start at **functions** call and end at **end** call.
```Lua
function functionName()
    ...
end

```


