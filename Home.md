Welcome to the JailPlusPlus wiki!

# Usage

### Download and Install
Make sure you've downloaded the latest version, stuck in your `plugins` folder, and restarted or reloaded your server!

## Commands
| Command | Description | Permission | Default perms |
| ------- | ----------- | ---------- | ------------- |
| `/jpp` OR `/jailplusplus` | Base command (Must have perm for others to work) | `jailplusplus.command` | All players |
| `/jpp help` | Shows you a list of commands you can use | `jailplusplus.command.help` | All players |
| `/jpp help [command]` | Shows you help for a specific command | `jailplusplus.command.help` | All players |
| `/jpp info` | Shows information about your own jailing (if you are in jail) | `jailplusplus.command.info` | All players |
| `/jpp info [player]` | Shows information about another player's jailing (if they are in jail) | `jailplusplus.command.info` | All players |
| `/jpp list` | Lists all the jail locations by name | `jailplusplus.command.list` | All players |
| `/jpp list players` | Lists all jailed players by name | `jailplusplus.command.list` | All players |
| `/jpp add <name>` | Sets your location to a new jail location with the given name | `jailplusplus.command.add` | Ops Only |
| `/jpp remove <name>` | Removes the jail location with the given name (players who were jailed there will still be there) | `jailplusplus.command.remove` | Ops Only |
| `/jpp jail <playername> <jailname> [bailamount] [reason]` | Jails the given player to the given jail. Bail amount and reason are optional and override default values from `config.yml` | `jailplusplus.command.jail` | Ops Only |
| `/jpp unjail <playername>` | Unjails the given player | `jailplusplus.command.jail` | Ops Only |
| `/jpp bail` | If you are in jail and have enough money to pay the bail, you pay it and get out | `jailplusplus.command.bail` | All players |
| `/jpp bail <playername>` | If the given player is in jail and you have enough money to pay the bail, you pay it and they get out | `jailplusplus.command.bail` | All players |
| `/jpp swap <playername>` | If the given player is in jail, you will take their place and they will be let out | `jailplusplus.command.swap` | All players |
| `/jpp escape` | Every so often you get a chance to escape. Cooldown time and escape chance can be configured in `config.yml` | `jailplusplus.command.escape` | All players |

## Other Permissions
| Permission | Description | Default Perms |
| ---------- | ----------- | ------------- |
| `jailplusplus.command.*` | Includes all command permissions | Ops Only |
| `jailplusplus.prevent.jail` | Players with this permission cannot be jailed | Ops Only |
| `jailplusplus.prevent.swap` | Players cannot take a jailed person's place if the jailed person has this permission | No players |

## Configuration Options
These are in `/plugins/JailPlusPlus/config.yml`

| Config option | Description | Type | Default |
| ------------- | ----------- | ---- | ------- |
| `jail-reason` | The default reason for jailing (This will be used when no reason is given in the command `/jpp jail` | String | `Breaking the rules` |
| `bail-amount` | The default amount of money needed to bail a player when no amount is specified in the command | Double | `50.0` |
| `percentage-of-success` | The chance that you will succeed in escaping! (In percentage) | Integer | `10` |
| `cooldown-time` | Time (in minutes) until you can use `/jpp escape` again | Integer | `20` | 

## Features to know about
* Players who are jailed cannot break or place blocks. The idea is you set the jail location to be inside an enclosed box, and when the players are jailed they cannot get out because they cannot break blocks. When they are unjailed they are teleported back.
* All information about jails and jailed players is saved when the server shuts down, restarts, or reloads. The data is saved in `jails.yml` and `players.yml`. Please do not modify the contents of those files, or you could break the plugin!


## Example usages
* `/jpp set cell1` - Stand in an enclosed room and type this
* `/jpp jail Notch cell1` - This would jail the player `Notch` in the jail location `cell1`
* `/jpp unjail Notch` - This would let the person `Notch` out of jail and back to where they were before
* `/jpp jail Dinnerbone cell2 75.0 Because he's Dinnerbone` - This would jail the player `Dinnerbone` to the jail location `cell2` (which would cause an error unless you've already defined this jail!), and would set the amount of money needed to bail this player out to `75.0` (in currency), and would set the jail reason to `Because he's Dinnerbone`.
* `/jpp info Dinnerbone` - This would show you all of the information about a jailed person, such asthe person who jailed that person, the jail name, the bail amount, and the reason they were jailed.
* `/jpp bail Dinnerbone` - If you have `75.0` currency in your account (whatever economy plugin the server uses) you will pay it and `Dinnerbone` will be let out.
* /jpp swap Dinnerbone` - `Dinnerbone` will be let out and teleported back to where he was, and you will be teleported into the same jail with all the same options.

## Features coming soon!
* Messages that support formatting/arguments
* Jailing a player for a certain amount of time (will be configurable)
* Allow multiple people to contribute to a bail cost