The configuration files of command chains are in the directory `{pluginfolder}/commandChains`. The file name (without `.yml`) will be considered as the chain name.

---

There is an example chain by default named `example`. To execute the command chain in game, just use `/commandchain execute example` and the things listed in the `commands` section will be done one by one.

It do wait for the returns before starting the next, but some commands will actually take effect asynchronously. For example `/multiverse-core:mvcreate` will return immediately although the world haven't been completely created.

---

