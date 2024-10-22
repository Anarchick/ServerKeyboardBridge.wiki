Skript is a Minecraft plugin for Paper/Spigot, which allows server owners and other people to modify their servers without learning Java. It can also be useful if you do know Java; some tasks are quicker to do with Skript, and so it can be used for prototyping etc.

Skript is very easy to understand and have plenty of tutorials on Youtube and forums !

Right now, ServerKeyboardBridge does not implement Skript but you can access it using the addon Skript-Reflect which allow to use Java inside Skript.
In the next release, I will implement native Skript support to make it easier :D

# Setup
1. Download the [latest Skript release](https://github.com/SkriptLang/Skript/releases) and put it in you plugins folder
2. Download the [latest Skript-reflect release](https://github.com/SkriptLang/skript-reflect/releases) and put it in you plugins folder
3. Start the server
4. Create the file `plugins/Skript/scripts/ServerKeyboardBridge.sk` and open it with any text editor (recommanded SublimeText 3 or VSCode)
5. Write this :
```js
import:
    fr.anarchick.skb.ServerKeyboardBridge
    fr.anarchick.skb.event.KeyPressedEvent
    fr.anarchick.skb.core.KeyEntry

function registerKeyEntry(id: string, name: string, description: string, category: string, keyCode: number):
    set {_keyEntry} to new KeyEntry({ServerKeyboardBridge}, {_id}, {_name}, {_description}, {_category}, {_keyCode})
    {ServerKeyboardBridge}.registerKey({_keyEntry})

on load:
    set {ServerKeyboardBridge} to ServerKeyboardBridge.getInstance()
    # 72 for key H , you can find the list here : https://www.glfw.org/docs/latest/group__keys.html
    registerKeyEntry("horse", "spawn your horse", "", "page 1", 72)
    # 77 is for key M
    registerKeyEntry("cmdMenu", "run /menu", "", "page 1", 77)

on KeyPressedEvent:
    set {_player} to event.getPlayer()
    set {_id} to event.getKey().getKey()

    if {_id} is "horse":
        spawn an horse at {_player}
    else if {_id} is "cmdMenu":
        make {_player} execute command "/say hi"
```
6. Do `/sk reload ServerKeyboardBridge` to apply the changes (You need to have the permission to run this command)
7. Done ! You can try your code when you press H (The client will need to reconnect to the server)

# Go further
I recommend you to learn Skript with tutorials. You will be free to make awesome scripts, Skript is unlimitless with a ton of addons. Take a look at the [documentation](https://skripthub.net/docs/) and all possibilities 

