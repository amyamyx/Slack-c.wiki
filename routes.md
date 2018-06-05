# Routes
## HTML
* `GET /  StaticPagesController`
***
## API Endpoints
session
POST /api/session - log in
DELETE /api/session - log out
### `users`
* `POST  /api/users` - sign up
* `GET   /api/users/:id` - user profile
* `PATCH /api/users/:id` - update a user

### `teams`
* `GET   /api/teams` - all the teams
* `GET   /api/teams/:id` - team information
* `POST  /api/teams` - create a team
* `PATCH /api/teams/:id` - update a team

### `channels`
[todo] delete channel
* `GET   /api/teams/:team_id/channels` - all the channels in a team
* `GET   /api/channels/:id` - channel information
* `POST  /api/teams/:team_id/channels` - create a channel in a team
* `PATCH /api/channels/:id` - update a channel
* `GET   /api/channels/:channel_id/messages` - all messages in a channel
* `POST  /api/channels/:channel_id/messages` - create a channel message

### `directs`
* `GET   /api/teams/:team_id/directs` - all the direct chats within a team
* `POST  /api/teams/:team_id/directs` - create a direct chat within a team
* `DELETE /api/directs/:id` - delete a direct chat
[todo] add a visible //
* `GET   /api/directs/:direct_id/messages` - retreive all messages in a direct chat
* `POST  /api/directs/:direct_id/messages` - add a message to an existing direct chat


### `messages`


### `stars`
* `POST   /api/channels/:channel_id/stars` - star a channel
* `POST   /api/directs/:direct_id/stars` - star a direct chat
* `DELETE /api/stars/:id` - unstar a channel or direct chat

***
[todo] add description to each route
## Frontend Routes
* `/login`
* `/signup`
* `/users/:userId` - user profile
* `/teams/new`
* `/teams/:teamId/channels` - modal pops up to view all channel in a team
* `/channels/new`
* `/messages/channel/:channelId`
* `/messages/directs/:directId`