# All Tables
* users
* teams
* team_memberships (join table)
* channels
* channel_memberships (join table)
* direct_chats
* direct_chat_memberships (join table)
* messages

***

# users
| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true
email | string | not null, unique true
role | string | 
session_token | string | not null, unique true
password_digest | string | not null


# teams
| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true
name | string | not null, unique true

# team_memberships
The join table of teams and users

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true
user_id | integer | not null
team_id | integer | not null

# channels
| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true
name | string | not null, unique in team scope
creator_id | integer | not null
team_id | integer | not null
purpose | string | 

# channel_membership
 The join table of channels and users

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true
user_id | integer | not null
channel_id | integer | not null


# direct_chats
| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true
team_id | integer | not null

# direct_chat_memberships
The join table of direct_chats and users

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true
user_id | integer | not null
direct_chat_id | integer | not null


# messages
| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true
sender_id | integer | not null
chatroom_type | string | not null, inclusion: DM or channel
chatroom_id | integer | not null
content | text | not null
