This page presents the API presented by the backend for the Games.

# Retreive a List of Games

 * Permissions required: None
 * Address: `/api/Games/GetAll`
 * Request `JSON`:
```JSON
    {
        "requested_games": "Number of requested games",
        "requested_games": 10,
        "request_offset": "Number of games to skip (for pagination)",
        "request_offset": 0,
    }
````
 * Response `JSON`:
```JSON
    {
        "games_returned": "Number of returned games",
        "games_returned": 10,

        "games": "List of the games, in order",
        "games": [{
            "title": "Game title",
            "statement": "Game statement",
            "game_id": "id of the game",
            "author_id": "id of creator of the game",
        }],
    }
```

### Create or Update a Game

The syntax used for creating and updating games is similar, and the API is the same.
The only difference is that the `game_id` field doesn't exist if the game is a new one.

 * Permissions required: Creator of the game for `Update`, signed-in for `Create`
 * Address: `/api/Games/Alter`
 * Request `JSON`:
```JSON
    {
        "title": "Game title",
        "statement": "Game statement",
        "game_id": "Id of the game. Doesn't exist if the game is a new one",
        "game_engine": "Engine of the game. Optional if the game is an update",
        "opfficial_bots": "Optional if the game is an update",
        "official_bots: [
            "bot_name": "Name of the bot (e.g. 'Naive Greedy'). Optional",
            "bot_code": "Code of the bot in C++",
        ]
    }
``` 
 * Response `JSON`:
