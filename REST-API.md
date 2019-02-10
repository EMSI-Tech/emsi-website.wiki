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
* (optional) type = "snippet" (default) | "detailed"
* (optional) continent = name of continent
* (optional) region = name of region
* (optional) name = name of church as in url

Note that all of these parameters are optional, so none are provided, by default, the service will return all locations as snippets.

# User Endpoints

## /api/user/login

### POST

...

## /api/user/isAuth

### GET

...

## /api/user/logout

### POST

...

## /api/user/password

### POST

...

## /api/user/isAdmin

### GET

...

## /api/user/isMasterAdmin

### GET

...

## /api/user/locations

### GET

...

## /api/user/users

### GET

...

## /api/user/profile

### GET

...

### PUT

...

### DELETE

...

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

