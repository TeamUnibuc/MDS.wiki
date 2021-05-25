# Introduction

This page presents the API presented by the backend for the account settings.

# Update Account Information

 * Permissions required: Signed in
 * Address: `/api/Account/Edit`
 * Request `JSON`:
```JSON
    {
        "FirstName": "New first name, doesn't exist if first name is not changed",
        "LastName": "New last name, doesn't exist if last name is not changed",

        "Username": "username of the user",        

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

        "FirstName": "New first name, doesn't exist if first name is not changed",
        "LastName": "New last name, doesn't exist if last name is not changed",
        "Email": "email of the user",
        "DateJoined": "date the user joined",
        "UserID": "id of the user",

        "EmailIsVisible": "true if user's email is public",
        "EmailIsVisible": true,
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