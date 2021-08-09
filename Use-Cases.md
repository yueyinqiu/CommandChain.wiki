Here are some use cases.

***
**Regenerate your resource world**
- Pre-installed plugins: [Multiverse-Core](https://dev.bukkit.org/projects/multiverse-core), [NWorldPermissions](https://github.com/yueyinqiu/NWorldPermissions/wiki);
- Pre-created world: 'resource_world'
- Pre-created mark (NWorldPermissions): 'lobby' to the lobby
- Follow [Command Chain Configuration](./Command-Chain-Configuration) and create a command chain called `res_regen` with these lines in `commands` section:
    - `- run-command nworldpermissions worlds control resource_world`
    - `- run-command nworldpermissions tp offline resource_world`
    - `- run-command nworldpermissions tp offline world`
    - `- run-command nworldpermissions tp offline world`
- Issue `/commandchain reload chains`;
- Issue '/wp worlds set display myWorld VIP_WORLDDDDDDDD';
- Give VIP Group the permission 'nworldpermissions.forfreeto.myWorld';
- Done.