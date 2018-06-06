# Database Schema
### All Tables
* `users` 
* `teams`
* `team_memberships` (joint table)
* `channels`
* `channel_memberships` (joint table)
* `directs`
* `direct_memberships` (joint table)
* `messages` (polymorphic)
* `stars` (polymorphic) 

***

## `users`
| Column           | Data Type        | Details          |  
| ---------------- | ---------------- | ---------------- |
`id` | integer | not null, primary key
`email` | string | not null, indexed, unique
`full_name` | string | not null
`display_name` | string | 
`session_token` | string | not null, indexed, unique
`password_digest` | string | not null
`role` | string | 
`img_url` | string | 

* index on `email`, `unique: true`
* index on `session_token`, `unique: true`

## `teams`
| Column           | Data Type        | Details          |  
| ---------------- | ---------------- | ---------------- |
`id` | integer | not null, primary key
`name` | string | not null, unique true

## `team_memberships`
The joint table of teams and users

| Column           | Data Type        | Details          |  
| ---------------- | ---------------- | ---------------- |
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key, indexed
`team_id` | integer | not null, foreign key, indexed

* `user_id` references `users`
* `team_id` references `teams`
* index on `[:team_id, :user_id], unique: true`
* index on `user_id`

## `channels`
| Column           | Data Type        | Details          |  
| ---------------- | ---------------- | ---------------- |
`id` | integer | not null, primary key
`name` | string | not null, unique in team scope
`creator_id` | integer | not null, foreign key, indexed
`team_id` | integer | not null, foreign key, indexed
`public` | boolean | not null, default true
`purpose` | string | 
* `creator_id` references `users`
* `team_id` references `teams`
* index on `creator_id`
* index on `team_id`

## `channel_membership`
 The joint table of channels and users

| Column           | Data Type          | Details          |  
| ---------------- | ------------------ | ---------------- |
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key, indexed
`channel_id` | integer | not null, foreign key, indexed

* `user_id` references `users`
* `channel_id` references `channels`
* index on `[:channel_id, :user_id], unique: true`
* index on `user_id`

## `directs`
Equivalent to direct messages in the real Slack. Named to avoid confusion with `messages` table

| Column           | Data Type        | Details          |  
| ---------------- | ---------------- | ---------------- |
`id` | integer | not null, primary key
`team_id` | integer | not null, foreign key, indexed
* `team_id` references `teams`
* index on `team_id`

## `direct_memberships`
The joint table of direct_chats and users

| Column           | Data Type         | Details          |  
| ---------------- | ----------------- | ---------------- |
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key, indexed
`direct_id` | integer | not null, foreign key, indexed
`visable` | boolean | not null, default true

* `user_id` references `users`
* `direct_id` references `directs`
* index on `[:direct_id, :user_id], unique: true`
* index on `user_id`

## `messages`
polymorphic associations

| Column           | Data Type        | Details          |  
| ---------------- | ---------------- | ---------------- |
`id` | integer | not null, primary key
`sender_id` | integer | not null, foreign_key, indexed
`chat_type` | string | not null, indexed
`chat_id` | integer | not null, indexed
`content` | text | not null
`created_at` | datetime | not null
* `sender_id` references `users`
* index on `sender_id`
* polymorphic
  * `chat_type` references `channels` or `directs`
  * `chat_id` references `channels` or `directs`
  * index on `[:chat_type, :chat_id]`

# **OR**

## `messages`
polymorphic associations

| Column           | Data Type        | Details          |  
| ---------------- | ---------------- | ---------------- |
`id` | integer | not null, primary key
`sender_id` | integer | not null, foreign_key, indexed
`messageable` | references | not null, polymorphic, indexed
`content` | text | not null
`created_at` | datetime | not null
* `sender_id` references `users`
* index on `sender_id`
* polymorphic:
  * `messageable_type` references `channels` or `directs`
  * `messageable_id` references `channels` or `directs`
  * `t.references :messageable, polymorphic: true, index: true`

migrating a polymorphic table
![migrating a polymorphic table](https://image.ibb.co/eW6BiT/Screen_Shot_2018_06_05_at_4_20_40_AM.png)




[BONUS] Need to update
## `stars`
| Column           | Data Type        | Details          |  
| ---------------- | ---------------- | ---------------- |
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign_key, indexed
`chat_type` | string | not null, inclusion of channels or directs
`chat_id` | integer | not null, foreign_key, indexed
* `user_id` references `users`
* index on `[:user_id, :chat_type, :chat_id], unique: true`
* polymorphic
  * `chat_type` references `channels` or `directs`
  * `chat_id` references `channels` or `directs`
  * index on `[:chat_type, :chat_id]`