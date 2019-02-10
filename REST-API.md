# Overview

This page contains a list of endpoints in the EMSI REST API. The REST API is integrated to the EMSI Server.

The endpoints are currently grouped into 3 major groups:
* search
* user
* admin

The search endpoint(s) are mainly used in the public website to retrieve church information.

The user endpoints are used to do user specific actions such as logging in and changing user information.

The admin endpoints are used in the admin website to make administrative content changes to users and locations. These endpoints provide enable the admins to content author the pages using the search endpoints.

# Search Endpoints

## /api/search

### GET

This endpoint should take in query parameters that filters out the final resulting array of locations.

**Query Params**
* (optional) type = (default) "snippet" | "detailed"
* (optional) continent = name of continent
* (optional) region = name of region
* (optional) name = name of church as in url

Note that all of these parameters are optional, so none are provided, by default, the service will return all locations as snippets.

# User Endpoints

## /api/user/login

### POST

This endpoint should be sent after the user authenticates with firebase on the front end. This means the firebase web api will handle the username and password authentication and set a cookie, That cookie will be sent to the server as part of this request so this service won't take any additional parameters. 

After verifying the user via NodeJS Firebase Admin SDK on the server, the service will send a redirection to the admin home page back to the client.

No action is needed on the client side provided that this service was called from a form post.

## /api/user/isAuth

### GET

This service should return success message if user is authenticated and a firebase id retrieved through the NodeJS Firebase Auth SDK.

## /api/user/logout

### POST

This service should stop the session on the server through the NodeJS Firebase Auth SDK and respond with a redirection to the log in screen.

## /api/user/password

### POST

This endpoint is used to manage the user's password.

There are 2 optionals: set new password and reset password

For setting a new password, the service must accept currentPassword and newPassword.
The service will validate the current password on the server side. 
If this is successful, the service will then change the user's password to the new password.

For resetting the user's password, the service will call a firebase auth function to reset the password and send an email to the user with a link to a form that will set a new password, The service will take in the user's email address.

## /api/user/isAdmin

### GET

This service does not need any parameters. It will send success response if the server, through the firebase nodejs auth and database apis, can validate that the user is in a firebase session and that the current user role is an admin.

## /api/user/isMasterAdmin

### GET

This service does not need any parameters. It will send success response if the server, through the firebase nodejs auth and database apis, can validate that the user is in a firebase session and that the current user role is a master admin.

## /api/user/locations

### GET

This service does not need any parameters. It will send success response if the server, through the firebase nodejs auth and database apis, can validate that the user is in a firebase session and that the current user role is an admin or master admin.

If the user is a master admin, then return the id's of all chruches.

If the user is an admin, then return the list if id's assigned to that user's profile.

## /api/user/users

### GET

This service does not need any parameters. It will send success response if the server, through the firebase nodejs auth and database apis, can validate that the user is in a firebase session and that the current user role is a master admin.

If the user is a master admin, then return the id's of all users.

If the user is not, then return error as only master admins can edit other user data.

## /api/user/profile

### GET

The user must be authenticated to retrieve the user profile. This service won't take any parameters. Assuming the cookie is set and the firebase session for the user exists, this service will connect to the database to get the current user's profile information.

### PUT

The user must be authenticated. In order to update the user profile, this service will take a json in the body that must match the profile schema. The service will validate the changes and attempt to connect to the database and update the properties.

### DELETE

The user must be authenticated. In order to delete the user profile, this service must accept the user's password. The service will then use the nodejs firebase admin sdk to validate the user's credentials and then delete this user and then clean up any data in the database.

Note that us action cannot be undone.

# Admin Endpoints

## /api/admin/createUser

### POST

...

## /api/admin/createLocation

### POST

...

## /api/admin/user/:id

### GET

...

### PUT

...

### DELETE

...

## /api/admin/location/:id

### GET

...

### PUT

...

### DELETE

...


## /api/admin/locations/:id/details

### GET

...

### PUT

...

## /api/admin/locations/:id/service

### GET

...

### PUT

...

### POST

...

### DELETE

...

## /api/admin/locations/:id/news

### GET

...

### PUT

...

### POST

...

### DELETE

...

## /api/admin/locations/:id/events

### GET

...

### PUT

...

### POST

...

### DELETE

...

## /api/admin/locations/:id/staff

### GET

...

### PUT

...

### POST

...

### DELETE

...

## /api/admin/locations/:id/ministries

### GET

...

### PUT

...

### POST

...

### DELETE

...

