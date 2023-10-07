
```
Add it in packages_requirements of your package "rounds"
Or Use Server.LoadPackage("rounds")
```

```lua
INIT_ROUNDS(ROUNDS_TBL)
```

# ROUNDS_TBL Keys
#### When you want to disable something use "CODE" like this ROUND_START_CONDITION = {"CODE"}

## - ROUND_TYPE
#### Required
* "BASIC"
* "TEAMS"
* "PERSISTENT_TEAMS"

* PERSISTENT_TEAMS is keeping the same teams between rounds, if you want, you can modify TEAMS_PLAYERS table correctly to swap players or whole teams in RoundEnding or RoundStarting event, or whatever you like. Teams are generated when the framework comes back from sleep, if you want to generate new ones, call GenerateTeamsTables() (In RoundStarting event when sleeping is false)

## - ROUND_TEAMS
#### Required when ROUND_TYPE is TEAMS
* {"AUTO_BALANCED", when_generated, {
        {},
        {},
}} - two teams
* {"PASSED_TEAMS", when_generated, {
        {},
        {},
}} (for fallback to Auto Balanced), fallback_to_autobalanced_when_nothing_passed} - pass the teams into the TEAMS_FOR_THIS_ROUND during the ROUND_PASS_TEAMS event
* {"CODE_BALANCED_TEAMS", when_generated, teams_count_func} - if counts passed are higher than player count then last teams aren't full, if counts passed are lower, some players won't start the round
* when_generated : "ROUNDSTART_GENERATION" (Default) or "LOBBYSTART_GENERATION"
* teams_count_func : function() return teams_counts end (teams_counts : {2, 3} 2 players in team 1, 3 players in team 2)

## - ROUND_START_CONDITION
#### Required
* {"PLAYERS_NB", number}

## - ROUND_END_CONDITION
#### Required
* {"REMAINING_PLAYERS", number, ignore_bots}
* {"REMAINING_PLAYERS_IN_TEAM", {team_1_number, team_2_number, ...}, ignore_bots} - Only when teams
* {"REMAINING_TEAMS", number_of_teams_remaining, ignore_bots} - only when teams (example 1, if one team remains then the round ends)

## - SPAWN_POSSESS
#### Required
* {"CAMERA"}
* {"CHARACTER", {Character params after location and rotation, param2, param3}}
* {"TRANSLATE_CAMERA", {Translate Params after location or rotation}}

## - SPAWNING
#### Required
* {"SPAWNS", {{Vector(), Rotator()}, {Vector(), Rotator()}, ...}, when_spawn}
* {"RANDOM_SPAWNS", {{Vector(), Rotator()}, {Vector(), Rotator()}, ...}, when_spawn}
* {"TEAM_SPAWNS", {{Team 1 spawns, {Vector(), Rotator()}, ...}, {Team 2 spawns, {Vector(), Rotator()}, ...}, ...}, when_spawn} - only when teams
* when_spawn : "ROUNDSTART_SPAWN" (Default) or "LOBBYSTART_SPAWN" (Requires lobby teams generation when teams)

## - WAITING_ACTION
#### Required
* {"FREECAM"}
* {"SPECTATE_REMAINING_PLAYERS", can_spec_other_teams}

## - PLAYER_OUT_CONDITION
#### Required
* {"DEATH", out_timeout_ms} (out_timeout_ms = 0 by default)

## - PLAYER_OUT_ACTION
#### Required
* {"RESPAWN"}
* {"WAITING"}

## - ROUNDS_INTERVAL_ms
#### Not required
* time_ms - how many time between rounds, when a game ended, after how many time it will start again

## - MAX_PLAYERS
#### Not required
* max_players_number - the framework will kick players if there is already too much of them on the server

## - CAN_JOIN_DURING_ROUND
#### Not required
* can_join - can players join the game when it has started, can be true or false

## - LOBBY_CONFIG
#### Not required
* {time_ms}

## - OVERRIDE_LOAD_EVENT
#### Not required
* {Event_Name} - the event that the gamemode will call when the package is reloaded

## - ROUNDS_DEBUG
#### Not required
* debug : print events called by the framework

## - VBOTS_CONFIG
#### Not required
* {"FILL", max_bots_fill}