There is only one section in `config.yml` currently. It's about the update checker.

If the checker is enabled, it will check for the latest version in a regular period then you can use the command `/commandchain version latest`.

The period will be 'update-checker.period'.  
Its unit is ['game tick'](https://minecraft.gamepedia.com/Tick#Game_tick), and its type is 'long integer'.  
If it is set smaller than '1', '36000' will be used instead.

The command `/commandchain reload config` won't affect this, you should restart your server to close it or change its period.  
It means that `/commandchain reload config` almost have no effect, but it will true reload the file.