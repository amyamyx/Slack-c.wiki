# All Tables
* users
* teams
* team_memberships (join table)
* channels
* channel_memberships (join table)
* direct_chats
* direct_chat_memberships (join table)
* channel_starring
* direct_chat_starring
* channel_messages
* direct_chat_messages

***

# users
| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key
email | string | not null, unique true
full_name | string | not null
display_name | string | 
session_token | string | not null, indexed, unique
password_digest | string | not null
role | string | 
img_url | string | 

# teams
| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key
name | string | not null, unique true

# team_memberships
The join table of teams and users

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key
user_id | integer | not null, foreign key(references users), indexed
team_id | integer | not null, foreign key(references teams), indexed

# channels
| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key
name | string | not null, unique in team scope
creator_id | integer | not null, foreign key(references users), indexed
team_id | integer | not null, foreign key(references teams), indexed
purpose | string | 

# channel_membership
 The join table of channels and users

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key
user_id | integer | not null, foreign key(references users), indexed, part of a unique combo index with channel_id
channel_id | integer | not null, foreign key(references users), indexed, part of a unique combo index with user_id


# direct_chats
| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key
team_id | integer | not null, foreign key(references teams), indexed

# direct_chat_memberships
The join table of direct_chats and users

| Column        | Data Type      | Details       |  
| ------------- | -------------- | ------------- |
id | integer | not null, primary key
user_id | integer | not null, foreign key(references users), indexed, part of a unique combo index with direct_chat_id
direct_chat_id | integer | not null, foreign key(references direct_chat), indexed, part of a unique combo index with user_id

# channel_starring 
| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true
user_id | integer | not null, foreign_key(references users), indexed
channel_id | integer | not null, foreign_key(references channels), indexed

# direct_chat_starring
| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true
user_id | integer | not null, foreign_key(references users), indexed
direct_chat_id | integer | not null, foreign_key(references direct_chats), indexed




# channel_messages
| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true
sender_id | integer | not null, foreign_key(references users), indexed
channel_id | integer | not null, foreign_key(references channels), indexed
content | text | not null


# direct_chat_messages
| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, unique true
sender_id | integer | not null, foreign_key(references users), indexed
direct_chat_id | integer | not null, foreign_key(references direct_chats), indexed
content | text | not null