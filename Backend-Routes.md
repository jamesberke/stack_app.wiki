## HTML
* `GET /` => StaticPagesController#root

## API Endpoints

### `users`
* `POST /api/users` => Create a new user
* `PATCH /api/users/:id` => Update an existing user
* `DELETE /api/users` => Delete an existing user 

### `session`
* `POST /api/session` => Log in a user
* `DELETE /api/session` => Log out a user

### `messages`
* `POST /api/messages` => Create a new message
* `PATCH /api/messages/:id` => Edit an existing message

### `channels`
* `GET /api/channels/:id` => Grab #Show page for specific channel rendering the message board
* `POST /api/channels` => Create new channel
* `DELETE /api/channels` => Delete channel as the Admin
