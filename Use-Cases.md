Here are some use cases.

***
**Regenerate your resource world**
- Pre-installed plugins: [Multiverse-Core](https://dev.bukkit.org/projects/multiverse-core), [NWorldPermissions](https://github.com/yueyinqiu/NWorldPermissions/wiki);
- Pre-created world: 'resource_world'
- Pre-created mark (NWorldPermissions): 'lobby' to the lobby
- Create a command chain called `res_regen` with the contents like this:
```yaml
# example.yml

# Please check out our wiki to learn more: https://github.com/yueyinqiu/CommandChain/wiki

go-on-even-failure: false
execute-permission: 'commandchain.chains.execute.res_regen'
print-permission: 'commandchain.chains.print.res_regen'

commands:
  # To notify the players that the world is going to be regenerated.
  - 'run-command say The resource world is going to regenerate itself!'
  - 'delay 100'
  
  # To control the world.
  - 'run-command nworldpermissions worlds control resource_world'
  - 'run-command say A protective cover emerged. No body can enter the resource world now.'
  - 'delay 100'

  # To notify the players that they're going to be teleported.
  - 'run-command say A strange power is going to teleport the players out from the resource world.'

  # A count down.
  - 'delay 100'
  - 'run-command say 3'
  - 'delay 100'
  - 'run-command say 2'
  - 'delay 100'
  - 'run-command say 1'
  - 'delay 100'

  # To teleport all the offline players first.
  - 'run-command nworldpermissions tp offline resource_world lobby'
  - 'run-command say Now all the offline players have been teleported out.'

  # Another count down.
  - 'delay 100'
  - 'run-command say 3'
  - 'delay 100'
  - 'run-command say 2'
  - 'delay 100'
  - 'run-command say 1'
  - 'delay 100'
  
  # To teleport all the online players now.
  - 'run-command nworldpermissions tp online resource_world lobby 2'
  # To teleport all the offline players again. (There may be players that get offline between the previous teleport commands.)
  - 'run-command nworldpermissions tp offline resource_world lobby'
  - 'run-command say Now all the players have been teleported out.'
  - 'delay 100'

  # To start regeneration.
  - 'run-command say Resource world is getting regenerating.'
  - 'run-command mvregen resource_world -s --keep-gamerules'
  - 'run-command mvconfirm'
  # A long delay to make sure the world have been regenerated before the next commands.
  - 'delay 1200'

  # To uncontrol the world.
  - 'run-command nworldpermissions worlds uncontrol resource_world'
  - 'run-command say The protective cover around the resource world has disappeared.'
```
- Issue `/commandchain reload chains`;
- Issue `/commandchain chains execute res_regen`;
- Done.