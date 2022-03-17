py2command has a command-like system, where commands are executed in order from top two bottom, and commands are formatted similarly to Minecraft commands. 

This page contains a full list of supported commands.

# Command List:

## py2command.say()
A wrapper for the `say` command in Minecraft. Takes the positional argument `text`.

`text` is the text you would like the command executor to say.

Usage: `py2command.say(text)`

Example: `py2command.say('Hello, World!')` will say "Hello, World!" in the chat.

## py2command.clear()
A wrapper for the `clear` command in Minecraft. Takes the positional arguments `targets`, `item [optional]`, `max_count [optional]`

`targets` is a string argument which is written just like a standard target (@a, @p, @s, @e, @r).

`item` is an optional string argument, specifying the item you want to clear.

`max_count` is an optional integer argument, specifying the number of `item` you want to clear. 

Usage: `py2command.clear(targets, item, max_count)`

Example: `py2command.clear('@p', 'dirt', 10)` will remove 10 dirt blocks from the nearest player's inventory.

## py2command.give()
A wrapper for the 'give' command in Minecraft. Takes the positional arguments `targets`, `item`, `nbt [optional]`, `count [default = 1]`

`targets` is a string argument which is written just like a standard target (@a, @p, @s, @e, @r).

`item` is a string argument, specifying the item you want to give.

`nbt` is formatted as a list, with each NBT value being it's own list index. All currently supported NBT values are [here](https://github.com/tbukfrc/py2command/wiki/NBT)

`count` is an integer argument, specifying the number of `item` you would like to give to the targeted player.

Usage: py2command.give(targets, item, nbt, count)

Example: `py2command.give('@a', 'diamond_sword', ['Name=Example Sword'], 2)` will give every player 2 diamond swords with the custom name "Example Sword"

## py2command.get_skull()
Gives the targeted player a player head of the specified player. Takes the positional arguments `targets`, `player`

`targets` is a string argument which is written just like a standard target (@a, @p, @s, @e, @r).

`player` is a string argument, which takes the player name of the head you want.

Usage: `py2command.get_skull(targets, player)`

Example: `py2command.get_skull('@p', 'Steve') will give the nearest player the head of the player named "Steve".