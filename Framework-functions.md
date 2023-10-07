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

### WaitingAction(ply)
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
