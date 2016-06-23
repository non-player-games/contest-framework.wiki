## Introduction

Game engine life cycle message flow from tournament manager.

Message flow:

1. Send `onCreate` to bots and game engine with list of players (player id and name)
  * Game player clients and game engine will respond with `ack`
2. Send `onStart` to game engine
  * Decide purpose later
3. Send `getState` to game engine with single player id (maybe with game player client id one by one)
  * Game engine responds with current game state for certain game player client
4. Proxy this game state to each game player client via `turnStart`
  * Game client responds back with their move
5. Proxy moves to game engine via `processMoves` (with all player moves)
6. Game engine may respond with `turnStart` (go back to step 3) or `gameFinish` with game outcome

# To game engine

```json
{
  "action": "onCreate | onStart | getState | processMoves",
  "body": {
    // whatever
  }
}
```