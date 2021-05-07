# Introduction

This page presents the API presented by the backend for the standings.

By standings, we mean:
 * Standings for a given game.
 * Global standings.

# Retrieve Problem Standings

Standings for a problem can be ordered in multiple ways:
 * By the number of submissions.
 * By the score.
 * Increasing / decreasing.

**People that show up the the problem standings are people who made at least one submission for the given problem.**

 * Permissions required: None
 * Address: `/api/Standings/GameStandings`
 * Request `JSON`:
```JSON
    {
        "requested_entries": "Number of requested standings entries",
        "requested_entries": 10,
        "request_offset": "Number of entries to skip (for pagination)",
        "request_offset": 0,
        "game_id": "id of the game we want to get standings to",

        "order_by": "By default is 'score'. Option: 'score' / 'submissions'",
        "result_order": "'increasing' or 'decreasing'. By default 'decreasing'",
    }
````
 * Response `JSON`:
```JSON
    {
        "entries_returned": "Number of returned games",
        "entries_returned": 10,

        "entries": "List of the entries, in order",
        "entries": [{
            "best_sumission_id": "id of the user's best submission",
            "submissions": "number of submissions",
            "submissions": 2,
            "score": "score of the player",
            "score": 100.3,
            "author_id": "id of user who got this place in the standings",
        }],
    }
```
# Retrieve Global Standings

Global standings can be ordered by:
 * By the number of submissions.
 * By the total score.
 * By the number of defeated bots.
 * Increasing / decreasing.

API of the global standings:
 * Permissions required: None
 * Address: `/api/Standings/Global`
 * Request `JSON`:
```JSON
    {
        "requested_entries": "Number of requested standings entries",
        "requested_entries": 10,
        "request_offset": "Number of entries to skip (for pagination)",
        "request_offset": 0,

        "order_by": "By default is 'score'. Option: 'score' / 'submissions' / 'defeated'",
        "result_order": "'increasing' or 'decreasing'. By default 'decreasing'",
    }
````
 * Response `JSON`:
```JSON
    {
        "entries_returned": "Number of returned games",
        "entries_returned": 10,

        "entries": "List of the entries, in order",
        "entries": [{
            "submissions": "number of submissions",
            "submissions": 2,
            "defeated_bots": "number of defeated bots",
            "defeated_bots": 34,
            "score": "score of the player",
            "score": 123.45,
            "author_id": "id of user who got this place in the standings",
        }],
    }
```