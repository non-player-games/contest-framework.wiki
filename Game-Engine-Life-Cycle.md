## Introduction
This is a place to hold the game interface

## Functions and Description

Function Name | Parameter | Description
---|---|---
game_setup | none | Serve as constructor for Game Engine to set up the game
game_start | none | Tell the game engine to start the game
turn_start | none | Initialize the turn (cleanup, etc ...)
turn_finish | none | Finishing the turn (resolving orders, scoring ... etc)
game_finish | none | Finishing up the game (scroing)


## Considering functions
Function Name | Parameter | Description
---|---|---
kill_player | player | Remove a player from the game (due to crash/timed out ... etc) [bot cause]
is_alive | player | Return boolean about player is still playing (maybe removed by game mechanics[lose])
game_over | none | Return boolean about whether game is over due to the terminal condition
get_state | none | Get the current game state for the streaming format
player_start | none | Send minimal starting information to get bot load up
get_player_state | player | Get the state of play from the game engine
do_moves | player, moves | processes a player's moves
do_all_moves | bot_moves | process all bots' moves at once
get_scores | none | used for ranking
get_stats | none | used for visualizer
get_replay | none | get compact replay of the game