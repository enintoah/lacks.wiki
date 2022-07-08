# Postgres Database Schema

## Users

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`name` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* Stores all users. 
* `session_token` is unique
* `name` is indexed and unique
* `has_many workspaces`
* `session_token` is indexed and unique

## Workspaces

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`name` | string | not null, indexed, unique
`owner_id` | integer | not null, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null

* Stores all Workspaces and the users who created them. 
* `name` is unique and indexed. 
* `has_many channels`
* `has_many users`
* `user_id` is indexed 

## Workspaces and Users Joins Table

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`workspace_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* Stores what users belong to what Workspace.
* `user_id` and `workspace_id` are foreign keys and are indexed. 


## Channels

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`workspace_id` | integer | not null, indexed, foreign key
`name` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* Stores all channels. 
* `belongs_to workspaces`
* `workspace_id` is a foreign key
*`workspace_id` is indexed  


## Users Join Table 

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`second_user_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* Stores which user is current messaging who. 
* `user_id` and `second_user_id` refer to people who are directly messaging each other. 
* does not store the messages themselves. 
* `user_id' and `second_user_id` are indexed and are foreign keys. 

## Users Message Table

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`author_id` | integer | not null, indexed, foreign key
`user_join_id` | integer | not null, indexed, foreign key
`user_id` | integer | not null, indexed, foreign key
`body` | text | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* Stores all the direct messages.
* `author_id` refers to who sent the message. It is a foreign key.
* `user_join_id` refers to the private message. 
* `user_id` refers to the second person who is receiving the message. 
* `author_id`, `user_join_id`, and `user_id` are indexed and foreign keys. 

## Channel Messages

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`channel_id` | integer | not null, indexed, foreign key
`user_id` | integer | not null, indexed, foreign key
`body` | text | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* Stores channel messages
* `channel_id` is a foreign key
* `belongs_to channels`
* `user_id` refers to the person sending the message. foreign key
* `channel_id` and `user_id` are indexed and foreign keys
