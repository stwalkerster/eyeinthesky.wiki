## Raw ##
Requires: Developer.
```
=raw <CMD>
```
Sends a raw IRC command to the server

## Config ##
Requires: Developer.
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
Requires: Superuser.
```
=quit
```
Stops the bot.

## Stalk ##
Requires: Advanced.
```
=stalk <addcmd>|<delcmd>|<setcmd>|list
```
```
<addcmd> := add <flag> [simple|complex]
<delcmd> := del <flag>
<setcmd> := set <flag> <simplevalue>|<complexvalue>
<simplevalue> := page|user|summary <regex>
<complexvalue> := xml <xml fragment>
```

Modifies stalk commands
Use "add <flag>" to add a new stalk flag, then "set <flag> user|page|summary <regex>" to set up the monitoring for that stalk.

## Access ##
Requires: Superuser.
```
=access list|<addcmd>|<delcmd>
```
```
<addcmd> := add <hostmask> Developer|Superuser|Advanced|Normal|Semiignored|Ignored
<delcmd> := del <hostmask>
```
Modifies the access list

# Future commands #
## Version ##
Requires: Developer.
```
=version update|<switchcmd>|list
```
```
<switchcmd> := switch <tag>
```
Updates the list of tags, updates the bot to the specified tag, and lists the available tags