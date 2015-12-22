## Introduction
This is a place to hold the game interface

## Functions and Description

Function Name | Parameter | Description
---|---|---
start_game | none | tell the game engine to start the game
start_turn | none | initialize the turn (cleanup, etc ...)
finish_turn | none | finishing the turn (resolving orders, scoring ... etc)
finish_game | none | finishing up the game (scroing)
kill_player | player | remove a player from the game (due to crash/timed out ... etc) [bot cause]
is_alive | player | return boolean about player is still playing (maybe removed by game mechanics[lose])
game_over | none | return boolean about whether game is over due to the terminal condition
get_state | none | get the current game state for the streaming format
get_player_start | none | sending minimal starting information to get bot load up
get_player_state | player | send player the state of the game
do_moves | player, moves | processes a player's moves
do_all_moves | bot_moves | process all bots' moves at once
get_scores | none | used for ranking
get_stats | none | used for visualizer
get_replay | none | get compact replay of the game