The configuration files of command chains are in the directory `{pluginfolder}/chains`.  
The file name (without `.yml`) will be considered as the chain name.

Only the files with `.yml` as its extension name will be recognized. For example `myChain.yaml` won't be loaded as a command chain configuration.

***

There is an example chain by default named `example`.  
To execute this command chain in game, just use `/commandchain chains execute example admitted 20` and you will know how it works.

***

The things listed in the `commands` section will be done one by one.

It do wait for the returns before starting the next, but some commands will actually take effect asynchronously.  
For example `/mvcreate` ([Multiverse-Core](https://dev.bukkit.org/projects/multiverse-core)) will return immediately although the world haven't been completely created.

***

Although the plugin is called `CommandChain`, there are not only commands. (But we will keep calling them 'command's.)  
Check out [Command Type](./Command-Type) later to get more details about the command types.

***

Placeholders are supported in lines. But don't confuse it with [PlaceholderAPI](https://www.spigotmc.org/resources/6245/).

Placeholders in the plugin is implemented with `java.text.MessageFormat.format(String pattern, Object ... arguments)`.  
That means, you can use placeholders like `{1}`, `{2}` in the lines, and the arguments of `/commandchain chains execute <chain> [arg1,arg2,...]` will be filled in the placeholders.  
`{1}` will always be replaced by `[arg1]`, `{2}` will be replaced by `[arg2]` and the like. `{0}` will always be name of the player who executes the command chain.

You can use `'{0}'` to use `{0}` as a part of the command text rather than a placeholder, and `''` will be considered as one `'`. Search with `java.text.MessageFormat.format(String pattern, Object ... arguments)` to know more.

***

Besides `commands` section, there are other sections in a chain configuration.

`go-on-even-failure` decides whether to continue the next line when the last failed to be executed. Note that if a command causes an exception, the execution will always get stopped regardless of this section.

`execute-permission` decides who can execute this chain. Set to `null` to allow everyone to use. Note that `commandchain.chains` is also required.

`print-permission` decides who can print this chain. Set to `null` to allow everyone to use. Note that `commandchain.chains` is also required.