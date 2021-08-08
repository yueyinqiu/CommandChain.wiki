The configuration files of command chains are in the directory `{pluginfolder}/commandChains`. The file name (without `.yml`) will be considered as the chain name.

---

There is an example chain by default named `example`. To execute the command chain in game, just use `/commandchain execute example` and the things listed in the `commands` section will be done one by one.

It do wait for the returns before starting the next, but some commands will actually take effect asynchronously. For example `/multiverse-core:mvcreate` will return immediately although the world haven't been completely created.

---

Although it's called `CommandChain`, there are not only commands.

The word before the first space(` `) of each line defines what type it is.

Currently there're only two types:
- c: command - to execute a command
- d: delay - to delay some time before the next line

Please check out the next page to get the details about the line types.

---

Placeholders are supported in lines. It is implemented with `java.text.MessageFormat.format(String pattern, Object ... arguments)`, but not `PlaceholderAPI`.

That means, you can use placeholders like `{1}`, `{2}` in the lines, and the extra arguments of `/commandchain execute <command_chain> <extra_arguments>` will be filled in the placeholders. `{0}` will be name of the player who executes the command chain.