This page presents the API presented by the backend for the Games.

# Retrieve a List of Games

Games can be ordered in multiple ways:
 * By the date the game was added.
 * By the number of submissions made to the game.
 * By the number of people who solved the game.
 * Increasing / decreasing.

 * Permissions required: None
 * Address: `/api/Games/GetAll`
 * Request `JSON`:
```JSON
    {
        "requested_games": "Number of requested games",
        "requested_games": 10,
        "requested_offset": "Number of games to skip (for pagination)",
        "requested_offset": 0,

        "order_by": "By default is 'solved'. Option: 'date' / 'solved' / 'submissions'",
        "result_order": "'increasing' or 'decreasing'. By default 'decreasing'",
    }
````
 * Response `JSON`:
```JSON
    {
        "games_found": "total number of games found",
        "games_found": 314,
        "games_returned": "Number of returned games",
        "games_returned": 10,

        "games": "List of the games, in order",
        "games": [{
            "title": "Game title",
            "statement": "Game statement",
            "game_id": "id of the game",
            "author_id": "id of creator of the game",
            "author_username": "username of the author (not yet implemented)",
        }],
    }
```

# Retrieve a Game

 * Permissions required: None
 * Address: `/api/Games/GetGame`
 * Request `JSON`:
```JSON
    {
        "game_id": "id of the game",
    }
````
 * Response `JSON`:
```JSON
    {
        "error_message": "Reason why the action failed. Doesn't exist if successful",
        "status": "'ok' if successful, 'fail' if not",
        "game": {
            "title": "Game title",
            "statement": "Game statement",
            "game_id": "id of the game",
            "author_id": "id of creator of the game",
            "author_username": "username of the author (not yet implemented)",
        }
    }
```


# Create or Update a Game

The syntax used for creating and updating games is similar, and the API is the same.
The only difference is that the `game_id` field doesn't exist if the game is a new one.

 * Permissions required: Creator of the game or administrator for `Update`, signed-in for `Create`
 * Address: `/api/Games/Alter`
 * Request `JSON`:
```JSON
    {
        "title": "Game title",
        "statement": "Game statement",
        "game_id": "Id of the game. Doesn't exist if the game is a new one",
        "author_id": "Id of the author (User Id)",
        "game_engine": "Engine of the game. Optional if the game is an update",
        "official_bots": "Optional if the game is an update",
        "official_bots": [{
            "bot_name": "Name of the bot (e.g. 'Naive Greedy'). Optional",
            "bot_code": "Code of the bot in C++",
        }]
    }
``` 
 * Response `JSON`:
```JSON
    {
        "error_message": "Reason why the action failed. Doesn't exist if successful",
        "status": "'ok' if successful, 'fail' if not",
        "game_id": "game id of the created / updated game. Exists if the action is successful",
    }
```

# Additional Game Details

If the user is an administrator or is the creator of the game, then he can additionally download the game engine and bots.

 * Permissions required: Creator of the game or administrator
 * Address: `/api/Games/Sources`
 * Request `JSON`:
```JSON
    {
        "game_id": "Id of the game",
    }
``` 
 * Response `JSON`:
```JSON
    {
        "error_message": "Reason why the action failed. Doesn't exist if successful",
        "status": "'ok' if successful, 'fail' if not",
        "game_engine": "Engine of the game",
        "official_bots": [{
            "bot_id": "id of the bot",
            "bot_name": "Name of the bot (e.g. 'Naive Greedy').",
            "bot_rank": "Rank of the bot",
            "code": "Code of the bot in C++",
            "date_submitted": "When the bot was submitted",
            "author_id": "ID of the author",
            "compilation_message": "Compilation message",
        }]
    }
```


# Delete a game

If the user is an administrator or is the creator of the game, then he can delete the game.

 * Permissions required: Creator of the game or administrator
 * Address: `/api/Games/Delete`
 * Request `JSON`:
```JSON
    {
        "game_id": "Id of the game",
    }
``` 
 * Response `JSON`:
```JSON
    {
        "error_message": "Reason why the action failed. Doesn't exist if successful",
        "status": "'ok' if successful, 'fail' if not",
    }
```
