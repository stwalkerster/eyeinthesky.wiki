## Raw ##
```
=raw <CMD>
```
Sends a raw IRC command to the server

## Config ##
```
=config <subcommand>
```
```
<subcommand> := <configcommand>|<setcommand>|save|rehash
<configcommand> := get|del <configoption>
<setcommand := set <configoption> <newvalue>
```
Sets a configuration option

## Quit ##
```
=quit
```
Stops the bot.

## Stalk ##
```
=stalk <addcmd>|<setcmd>
```
```
<addcmd> := add|del <flag>
<setcmd> := set <flag> user|page|summary <regex>
```

Modifies stalk commands
Use "add <flag>" to add a new stalk flag, then "set <flag> user|page|summary <regex>" to set up the monitoring for that stalk.

## Access ##
```
=access list|<addcmd>|<delcmd>
```
```
<addcmd> := add <hostmask> Developer|Superuser|Advanced|Normal|Semiignored|Ignored
<delcmd> := del <hostmask>
```
Modifies the access list