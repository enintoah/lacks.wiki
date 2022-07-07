# Backend Routes

## HTML

* `GET/` - `StaticPagesController#root`

## API Endpoints

`Workspaces` 

* `GET /api/workspaces` - returns all workspaces for a user
* `POST /api/workspaces` - creates a workspace for a user 

`Session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

`Workspace Messages`
* `GET /api/workspacemessages` - retrieves all channels, direct messages, and messages for a certain workspace

`Channel` 
* `POST /api/channel` - create a channel

`Channel Messages` 
* `POST /api/channelmessages` create a channel message 

`Direct Message` 
* `POST /api/dm` - create a direct message

`Private Message` 
* `POST /api/pm` - create a private message 
