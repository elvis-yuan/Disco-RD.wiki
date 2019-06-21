## HTML  
* `GET / StaticPagesController#root`
## API Endpoints  
### `users`
* `POST /api/users` - sign-up  
* `GET /api/users/:id` - get user information 
* `GET /api/users/:user_id/servers` - retrieve all servers a user belongs to 
### `session`  
* `POST /api/session` - log-in  
* `DELETE /api/session` - log-out  
### `servers`  
* `GET /api/users/:id/servers` - get all servers user is connected to
* `POST /api/servers` - create server  
* `DELETE /api/servers` - delete server
* `PATCH /api/servers` - update server information  
* `POST /api/servers/join` -join server
* `DELETE /api/servers/leave` -leave server
* `GET /api/servers/directmessages` -retrieve direct message channels
### `channels`  
* `GET /api/servers/:server_id/channels` - get all channels within server  
* `POST /api/servers/:server_id/channels` -create new channel
* `PATCH /api/channels/:id` - update channel information  
* `DELETE /api/channels/:id` - delete channel  
* `POST /api/servers/:server_id/channels/directmessage` -create a direct message channel

### `messages`  
* `GET /api/channels/:channel_id/messages/` - get all messages posted in a channel    
* `POST /api/channels/:channel_id/messages/` - create a message  


