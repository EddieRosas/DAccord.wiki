# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
## `users`
* `GET /api/users/:id` - returns the username and information of a user 
* `POST /api/users` - signs up a new user

## `session`
* `POST /api/session` - logs in a user
* `DELETE /api/session` - logs out a user

## `servers`
* `GET /api/servers` - Retrieves all servers associated with the user
* `POST /api/servers` - Creates a new server for the user
* `PATCH /api/servers/:id` - Updates a current server only if the server leader id matches the user's id
* `DELETE /api/servers/:id` - Deletes a server only if the server leader id matches the user's id

## `channels`
* `GET /api/channels` - returns all channels of a particular server
* `POST /api/channels` - creates a new channel
* `DELETE /api/channels/:id` - deletes a channel

## `messages`
* `GET /api/channels/:id/messages` - returns all the messages of the indicated channel within a particular server
* `POST /api/channels/:id/messages` - creates a message
* `PATCH /api/channels/:id/messages/:id` - edits a message
* `DELETE /api/channels/:id/messages/:id` - deletes a message