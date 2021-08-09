Although the plugin is called `CommandChain`, there are not only commands. (But we will keep calling them 'command's.)  
The word before the first space(` `) of each line in chains' configurations defines what type the command is.

Currently there're only two types.

***
**`run-command`**  
Use this type if you want to execute a command.

Syntax: `run-command <command>`

The command will be executed by console. You can use `execute` command (Minecraft), `sudo` command ([EssentialsX](https://www.spigotmc.org/resources/9089/)) or some other similar commands to let a player to execute the command.

***
**`delay`**  
Use this type if you want to delay some time before the next line.

Syntax: `delay <time>`

The time is in [`game tick`](https://minecraft.gamepedia.com/Tick#Game_tick)s.


