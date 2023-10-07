## RoundEnding() - Right before the round ends

## RoundEnded() - After the round ended, (before checking to start new round)

## RoundStarting(sleeping) - Right before round start logic
* sleeping : does the framework was sleeping before starting lobby or round

## RoundStart(sleeping) - After the round started
* sleeping : does the framework was sleeping before starting lobby or round

## RoundPlayerSpawned(ply)
* ply : the player that spawned

## RoundPlayerOut(ply)
### Also called when Out Action is "RESPAWN", called before the PLAYER_OUT_ACTION
* ply : the player that should be out of the round

## RoundPlayerWaiting(ply)
* ply : the player that waits

## RoundPlayerJoined(ply)
### Use this to replace Player Spawn event
* ply : the player that joined

## RoundPlayerOutDeath(char, ...)
### Use this to replace Character Death event, called before the character gets destroyed, only called when PLAYER_OUT_CONDITION is DEATH, called before the out_timeout_ms delay
* char : the character that died
* ... : other death params

## LobbyStarting(sleeping)
* sleeping : does the framework was sleeping before starting lobby

## LobbyStarted(sleeping)
* sleeping : does the framework was sleeping before starting lobby

## LobbyEnding(sleeping)
* sleeping : does the framework was sleeping before starting lobby
### Called right before the round start condition and round start function

## ROUND_PASS_TEAMS()
### Pass the teams in that event example : TEAMS_FOR_THIS_ROUND = { {ply1}, {ply2} }

## Rounds_Sleeping(sleeping)
### When the variable gets changed, this means the framework is going to sleep or if it is waking up