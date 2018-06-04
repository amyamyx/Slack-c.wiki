# Routes
## HTML
* `GET /  StaticPagesController`
## Frontend Routes
* `/login`
* `/signup`
* `/users/:userId` - User Profile
* `/teams/new`
* `/teams/:teamId/channels` - Browse all channels in a team
* `/channels/new`
* `/messages/channel/:channelId`
* `/messages/directChats/:directChatId`


## API Endpoints
* `[GET/POST] /login`
* `/signup`
* `/users/:userId`
* `/teams`
* `/teams/new`
* `/teams/:teamId/channels`
* `/channels/:channelId`
* `/teams/:teamId/directChats`
* `/directChats/:directChatId`
* `/teams/:teamId/stars`
* `/teams/:teamId`


### `users`
* `POST  /api/users` - sign up
* `GET   /api/users/:id` - user profile
* `PATCH /api/users/:id` - update user information

### `teams`
* `GET   /api/teams` - all the teams of the current user
* `GET   /api/teams/:id` - team information
* `POST  /api/teams` - create a new team
* `PATCH /api/teams/:id` - update team information

### `channels`
* `GET   /api/teams/:team_id/channels` - all the channels in a team
* `GET   /api/channels/:id` - channel information
* `POST  /api/teams/:team_id/channels` - create a new channel in a team
* `PATCH /api/channels/:id` - update channel information

### `direct_chats`
* `GET   /api/teams/:team_id/direct_chats` - all the direct chats in a team
* `POST  /api/teams/:team_id/direct_chats` - create a new direct chat in a team
* `DELETE /api/direct_chats/:id` - delete a direct chat

### `messages`
* `GET   /api/channels/:channel_id/messages` - all messages in a channel
* `POST  /api/channels/:channel_id/messages` - create a new channel message
* `GET   /api/direct_chats/:direct_chat_id/messages` - all messages in a direct chat
* `POST  /api/direct_chats/:direct_chat_id/messages` - create a new direct message

### `stars`
* `POST   /api/channels/:channel_id/stars` - star a channel
* `POST   /api/direct_chats/:direct_chats_id/stars` - star a direct chat
* `DELETE /api/stars/:id` - unstar a channel or direct chat