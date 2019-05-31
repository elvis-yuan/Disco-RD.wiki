## HTML  
* `GET / StaticPagesController#root`
## API Endpoints  
### `users`
* `POST /api/users` - sign-up  
* `GET /api/users/:id` - get user information  
### `session`  
* `POST /api/session` - log-in  
* `DELETE /api/session` - log-out  
### `servers`  
* `GET /api/users/:id/servers` - get all servers user is connected to
* `POST /api/servers` - create server  
* `DELETE /api/servers` - delete server
* `PATCH /api/servers` - update server information  
* `POST /api/servers/join` -join server
### `channels`  
* `GET /api/servers/:id/channels` - get all channels within server  
* `PATCH /api/channels/:id` - update channel information  
* `DELETE /api/channels/:id` - delete channel  

### `messages`  
* `GET /api/channels/:id/messages/` - get all messages posted in a channel    
* `POST /api/channels/:id/messages/` - create a message  
* `PATCH /api/messages/` - update a message  
* `DELETE /api/messages` - delete a message  


