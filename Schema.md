# Postgres Database Schema

## Users

column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string | not null, indexed, unique
email | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

* Stores all users. 

## Workspaces

column name | data type | details
-- | -- | --
id | integer | not null, primary key
name | string | not null, indexed, unique
user_id | integer | not null, indexed
created_at | datetime | not null
updated_at | datetime | not null

* Stores all Workspaces and the users who created them. 
* has_many channels

## Workspaces and Users Joins Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
user_id | integer | not null, indexed, foreign key
workspace_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

* Stores what users belong to what channel. 

## Channels

column name | data type | details
-- | -- | --
id | integer | not null, primary key
workspace_id | integer | not null, indexed, foreign key
name | string | not null
created_at | datetime | not null
updated_at | datetime | not null

* Stores all channels. 
* belongs_to workspaces

## Users Join Table 

column name | data type | details
-- | -- | --
id | integer | not null, primary key
user_id | integer | not null, indexed, foreign key
second_user_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

* Stores which user is current messaging who. 

## Users Message Table

column name | data type | details
-- | -- | --
id | integer | not null, primary key
author_id | integer | not null, indexed, foreign key
user_join_id | integer | not null, indexed, foreign key
user_id | integer | not null, indexed, foreign key
body | text | not null
created_at | datetime | not null
updated_at | datetime | not null

* Stores all the messages. 

## Channel Messages

column name | data type | details
-- | -- | --
id | integer | not null, primary key
channel_id | integer | not null, indexed, foreign key
user_id | integer | not null, indexed, foreign key
body | text | not null
created_at | datetime | not null
updated_at | datetime | not null

* Stores channel messages.
