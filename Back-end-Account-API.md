# Introduction

This page presents the API presented by the backend for the account settings.

# Update Account Information

 * Permissions required: Signed in
 * Address: `/api/Account/Edit`
 * Request `JSON`:
```JSON
    {
        "first_name": "New first name, doesn't exist if first name is not changed",
        "last_name": "New last name, doesn't exist if last name is not changed",

        "username": "username of the user",        

        "email_is_visible": "true if user's email is public",
        "email_is_visible": true,
    }
````
 * Response `JSON`:
```JSON
    {
        "error_message": "Reason why the action failed. Doesn't exist if successful",
        "status": "'ok' if successful, 'fail' if not",
    }
```

# Retrieve Account Information

 * Permissions required: Signed in
 * Address: `/api/Account/Details`
 * Request `JSON`:
```JSON
    {
        
    }
````
 * Response `JSON`:
```JSON
    {
        "error_message": "Reason why the action failed. Doesn't exist if successful",
        "status": "'ok' if successful, 'fail' if not",

        "first_name": "New first name, doesn't exist if first name is not changed",
        "last_name": "New last name, doesn't exist if last name is not changed",
        "email": "email of the user",
        "date_joined": "date the user joined",
        "user_id": "id of the user",

        "email_is_visible": "true if user's email is public",
        "email_is_visible": true,
    }
```

# Delete Account

 * Permissions required: Signed in
 * Address: `/api/Account/Delete`
 * Request `JSON`:
```JSON
    {
        
    }
````
 * Response `JSON`:
```JSON
    {
        "error_message": "Reason why the action failed. Doesn't exist if successful",
        "status": "'ok' if successful, 'fail' if not",
    }
```