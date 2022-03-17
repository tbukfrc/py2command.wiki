py2command doesn't usually care about where you put commands, with the exception of the end_code() command. Here is a general setup for a python command script:

```py
import py2command as p2c
p2c.is_repeating(False)

p2c.say('Example Code!')

p2c.give('@p', 'iron_block', ['Name=Example Name,This is an example of lore'], 3)

p2c.end_code('example_command_filename')
```

The line `p2c.end_code()` marks the end of the command block string, and py2command will stop saving commands after that point. The argument is the filename. Make sure to put this at the end of your commands!

`p2c.is_repeating()` defaults to false, and as of now only changes the type of the first command block from `[IMPULSE]` to `[REPEAT]` when true. In the future, this command will change the command block in the auto importer.

Output of above script:
[example_command_filename.txt](https://github.com/tbukfrc/py2command/files/8289963/example_command_filename.txt)