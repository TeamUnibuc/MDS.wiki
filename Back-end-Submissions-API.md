This page presents the API presented by the backend for the Submissions.

# Retreive a List of Submissions

The submissions can we obtained using various criteria:
 * The game the submission was made to.
 * The user the submission was made by.

Additionally, submissions can be ordered in multiple ways:
 * By submission date.
 * By the score.
 * Increasing / Decreasing.

Description of the API:

 * Permissions required: None
 * Address: `/api/Submissions/GetAll`
 * Request `JSON`:
```JSON
    {
        "requested_submissions": "Number of requested submissions",
        "requested_submissions": 10,
        "requested_offset": "Number of submissions to skip (for pagination)",
        "requested_offset": 0,
        
        "game_id": "If exists, the submissions have to be made to this game",
        "user_id": "If exists, the submissions have to be made by the user",
        "order_by": "By default is 'date'. Option: 'date' / 'score'",
        "result_order": "'increasing' or 'decreasing'. By default 'decreasing'",
    }
````
 * Response `JSON`:
```JSON
    {
        "error_message": "Reason why the action failed. Doesn't exist if successful",
        "status": "'ok' if successful, 'fail' if not",

        "submissions_found": "number of found submissions",
        "submissions_found": 314,
        "submissions_returned": "Number of returned submissions",
        "submissions_returned": 10,

        "submissions": "List of the submissions, in order",
        "submissions": [{
            "date": "date of the submission",
            "score": "score of the submission",
            "game_id": "id of the game",
            "author_id": "id of creator of the submission",
            "author_username": "username of the author",
            "submission_id": "id of the submission",
        }],
    }
```

# Get a Submission's details

A user can't see the code or logs of a submission, unless he is authorized to view the submission's code, which can happened in 4 cases:
 * The user is an administrator.
 * The user is the owner of the game the submission was made to.
 * The user is the owner of the submission.
 * The user solved the game the submission was made to.

Note that if the submission isn't done evaluating yet, then only a subset of the described JSON will be returned.

Description of the API:

 * Permissions required: Described above
 * Address: `/api/Submissions/Details`
 * Request `JSON`:
```JSON
    {
        "submission_id": "Id of the submission",
    }
````
 * Response `JSON`:
```JSON
    {
        "error_message": "Reason why the action failed. Doesn't exist if successful",
        "status": "'ok' if successful, 'fail' if not",
        
        "date": "date of the submission",
        "score": "score of the submission",
        "game_id": "id of the game",
        "author_id": "id of creator of the submission",
        "submission_id": "id of the submission",
        
        "compiled": "Returns whether the submission compiled or not",
        "compiled": true,

        "compilation_message": "Message given by the compiler, in case of compilation error",
        
        "results": "Results of the submission against each bot",
        "results": [{
            "logs": "logs of the fight",
            "won": "true or false - booleans, not strings",
        }],

        "finished_evaluation": "true / false -- as booleans, not strings",
    }
```

# Create a new Submission

 * Permissions required: Signed-in
 * Address: `/api/Submissions/New`
 * Request `JSON`:
```JSON
    {
        "game_id": "Id of the game. Doesn't exist if the game is a new one",
        "submission_code": "C++ code of the submission",
    }
``` 
 * Response `JSON`:
```JSON
    {
        "error_message": "Reason why the action failed. Doesn't exist if successful",
        "status": "'ok' if successful, 'fail' if not",
        "submission_id": "id of the submission if successful",
    }
```

