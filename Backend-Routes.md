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
* `GET /api/servers` - returns all servers current user is either an owner or a member of
* `POST /api/servers` - creates a new server for the user
* `PATCH /api/servers/:id` - updates a current server only if the server owner id matches the current user's id
* `DELETE /api/servers/:id` - deletes a server if the server owner id matches the current user's id

## `channels`
* `GET /api/servers/:server_id/channels` - returns all channels of a particular server
* `GET /api/servers/:server_id/channels/:channel_id` - returns a channel on a server
* `POST /api/servers/:server_id/channels` - creates a new channel within a particular server if server's owner id matches current user's id
* `DELETE /api/servers/:server_id/channels/:channel_id` - deletes a channel if server's owner id matches current user

## `messages`
* `GET /api/servers/:server_id/channels/:channel_id/messages` - returns all the messages of the indicated channel within a particular server
* `POST /api/servers/:server_id/channels/:channel_id/messages` - creates a message for a particular channel
* `PATCH /api/servers/:server_id/channels/channel_id/messages/:message_id` - edits a message on a particular channel
* `DELETE /api/servers/:server_id/channels/channel_id/messages/:message_id` - deletes a message on a particular channel