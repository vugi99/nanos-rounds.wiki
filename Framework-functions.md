# Server functions

## RoundEnd() - call this to end the round
#### Returns true on success

## RESET_SPAWNS_TABLE()
### INTERNAL : reset the cached spawns (when someone spawns, the spawn where he spawned is removed from the cache, when there is 0 spawns remaining, the cache is rebuilt)

## RoundStart(sleeping) - call this to start the round
* sleeping : INTERNAL (used to pass the sleeping state from LobbyStart in case the framework woke up there)
#### Returns true on success

## LobbyStart()
#### Returns true on success

## LobbyEnd(sleeping)
* sleeping : INTERNAL (used to pass the sleeping state from LobbyStart)
#### Returns true on success

### WaitingAction(ply, team)
### INTERNAL : Do the waiting action on a player

## GetSpawn(team)
* team : optional team param to get spawn for a team
#### Returns a spawn

## SpawnPlayer(ply, respawn)
### Spawn the player
* ply : the player to spawn
* respawn : internal param when he is respawned (won't remove the character)
#### Returns true on success

## RoundStartCondition()
#### Returns true if the start condition is met

## RoundEndCondition()
#### Returns true if the end condition is met

## RoundsPlayerOut(ply)
### Player gets out of the round (will call PLAYER_OUT_ACTION)

## HandlePlayerJoin(ply, more_joining) - INTERNAL

## GenerateTeamsTables()
### Call this to regenerate teams tables (useful for PERSISTENT_TEAMS, call it in RoundStarting event when sleeping is false)

## PlayerEnterTeam(ply)

## SpawnEveryone()

## RoundsBotsJoin()
* Make bots join according to rounds config

## FirstSpawningLogic(key_to_check)
* key_to_check : is something like ROUNDSTART_SPAWN or LOBBYSTART_SPAWN
Makes people spawn depending on rounds config values and PER_TEAM_CONFIG stuff

## PackageLoadFunc()
What is called after package gets loaded, use overwrite load event thing to delay that call

## HandlePlayerDestroy(ply)



# Shared functions

## GetTeamConfigValue(team, key)
* Gets correct config key for a team, team can be nil (Using PER_TEAM_CONFIG or what's globally available in the ROUNDS_CONFIG table, PER_TEAM_CONFIG is privilegied if the key exists there according to the team)

## shuffle_table_w_number_indexes(tbl)
* Reorder table that has number indexes without holes

## TableRandomIndexes(tbl)
* Returns a table like that {3, 2, 1, 5, 4}, values represent indexes present in the original table, only works for tables with number indexes

## Random_Reorder_Table(tbl)
* Same as shuffle but supports tables with number indexes containing holes, it is just filling holes then reordering it randomly.

## GetTeamConfigValueWBool(team, key)
Same as GetTeamConfigValue but returns : config, is_team_config
