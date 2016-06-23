## Introduction

Game engine life cycle message flow from tournament manager.

Message flow:

1. Send `onCreate` to bots and game engine
2. Game player clients and game engine will respond with `ready/ack`
3. Send `onStart` to game engine
4. Send `turnStart` to game engine (maybe with game player client id one by one)
5. Game engine responds with current game state for certain game player client
6. Proxy this game state to game player client via `turnStart`
7. Bot responds with their move
8. Proxy moves to game engine via `turnFinish`
9. Game engine may respond with `turnStart` (go back to step 4) or `gameFinish` with game outcome
