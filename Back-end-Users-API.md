# Introduction

This page presents the API presented by the backend for the user-related operations.

# Request User Details

 * Permissions required: None
 * Address: `/api/Users/Get`
 * Request `JSON`:
```JSON
    {
        "user_id": "id of the user",
    }
````
 * Response `JSON`:
```JSON
    {
        "first_name": "first name of the user",
        "last_name": "last name of the user",
        "date_joined": "date the user joined",
        "email": "email of the user. Field appears if the email is public",
    }
```
