# Routes
## HTML
* `GET /  StaticPagesController`
***
## API Endpoints

### `session`
* `POST   /api/session` - log in
* `DELETE /api/session` - log out

### `users`
* `POST  /api/users` - sign up

### `teams`
* `GET   /api/teams` - all the teams
* `GET   /api/teams/:id` - retreive information of a specific tea
* `POST  /api/teams` - create a team
* `PATCH /api/teams/:id` - update a team

### `channels`
* `GET   /api/teams/:team_id/channels` - all the channels in a team
* `GET   /api/channels/:id` - channel information
* `POST  /api/teams/:team_id/channels` - create a channel in a team
* `PATCH /api/channels/:id` - update a channel
* `DELTET /api/channels/:id` - delete a channel
* `GET   /api/channels/:channel_id/messages` - all messages in a channel
* `POST  /api/channels/:channel_id/messages` - create a channel message

### `directs`
* `GET   /api/teams/:team_id/directs` - all the direct chats within a team
* `POST  /api/teams/:team_id/directs` - create a direct chat within a team
* `PATCH /api/directs/:id` - update a direct chat's visibility on the sidebar
* `GET   /api/directs/:direct_id/messages` - retreive all messages in a direct chat
* `POST  /api/directs/:direct_id/messages` - add a message to an existing direct chat

***

## Frontend Routes
* `/home` - show welcome page if not logged in
* `/login` - modal pops up to show session form
* `/signup` - modal pops up to show sesssion form
* `/` - show the # general channel after logging in
* `/channels` - browse all and join new channels
* `/channels/new` - create a new channel
* `/directs/new` - create a new conversation