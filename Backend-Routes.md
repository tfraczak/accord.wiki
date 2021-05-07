<a name="top"></a>
[Home](https://github.com/tfraczak/accord/wiki/) | [MVP-List](https://github.com/tfraczak/accord/wiki/MVP-List) | [Schema](https://github.com/tfraczak/accord/wiki/Schema) | [Sample State](https://github.com/tfraczak/accord/wiki/Sample-State) | Backend Routes | [Frontend Routes](https://github.com/tfraczak/accord/wiki/Frontend-Routes)

---

# Backend Routes

*TABLE OF CONTENTS*
1. [`users`](#users)
2. [`session`](#session)
3. [`servers`](#servers)
4. [`channels`](#channels)
5. [`conversations`](#conversations)
6. [`memberships`](#memberships)
7. [`messages`](#messages)
8. [`roles`](#roles)
9. BONUS: [`user_relationships`](#user_relationships)
10. BONUS: [`mentions`](#mentions)

---

## HTML
`GET /` `StaticPagesController#root` - root HTML view for React hook.

---

## API Endpoints
### `users` <a name="users" />
1. `GET /api/users/:id` - returns a particular user's profile info (`users#show`)
2. `POST /api/users` - sign up (create/add user in database) (`users#create`)
3. `PATCH /api/users/:id` - updating user's profile/database info if current user (`users#update`)
4. `DELETE /api/users/:id` - delete if current_user.id == user.id (`users#destroy`)
5. `GET /api/servers/:server_id/users` - returns a collection of `User` instances for a particular server (`users#index`)
6. `GET /api/conversations/:conversation_id/users` - returns a collection of `User` instances for a particular conversation (`users#index`)

*NOTES*
* `users#index` will contain logic to check from which path the index action is being requested, `api/servers` or `api/conversations`.

[Top](#top)

### `session` <a name="session" />
1. `POST /api/session` - sign in (`session#create`)
2. `DELETE /api/session` - logout (`session#destroy`)

[Top](#top)

### `servers` <a name="servers" />
1. `POST /api/servers` - create a new server, and makes the creator the owner/admin/member (`servers#create`)
2. `PATCH /api/servers/:id` - update server info if current_user == owner (`servers#update`)
3. `DELETE /api/servers/:id` - deletes server from database if current_user == owner (`servers#destroy`)
4. `GET /api/users/:user_id/servers` - fetches a collection of `Server` instances for a particular `User` (`servers#index`)

*NOTES*
* Route #4 can be used to get all servers for the current user or shared servers between two users if `current_user.id != :user_id`.


[Top](#top)

### `channels` <a name="channels" />
1. `POST /api/channels` - create and new channel (`channels#create`)
2. `PATCH /api/channels/:id` - update existing channel (`channels#update`)
3. `DELETE /api/channels/:id` - delete existing channel if owner or server admin (`channels#destroy`)
4. `GET /api/servers/:server_id/channels` - returns all channels on a particular server (`channels#index`)

[Top](#top)

### `conversations` <a name="conversations" />
1. `GET /api/users/:user_id/conversations` - returns all conversations for a particular user (`conversations#index`)
2. `POST /api/conversations` - creates a new private conversation (`conversations#create`)

[Top](#top)

### `memberships` <a name="memberships" />
1. `POST /api/memberships` - create a new server or conversation membership for a user (`memberships#create`)
2. `PATCH /api/memberships/:id` - update membership info like local_username or admin status of a particular user (`memberships#update`)
3. `DELETE /api/memberships/:id` - delete a user's membership to conversation or a server (`memberships#destroy`)

[Top](#top)

### `messages` <a name="messages" />
1. `POST /api/messages` - create a new message (`messages#create`)
2. `PATCH /api/messages/:id` - update an existing message (`messages#update`)
3. `DELETE /api/messages/:id` - delete an existing message (`messages#destroy`)
4. `GET /api/channels/:channel_id/messages` - fetches messages for a particular channel (`messages#index`)
5. `GET /api/conversations/:conversation_id/messages` - fetches messages for a particular private conversation (`messages#index`)

*NOTES*
* `messages#index` will contain logic to check from which path the index action is being requested, `api/channels` or `api/conversations`.

[Top](#top)

### `roles` <a name="roles" />
1. `POST /api/roles` - creates a new role record (`roles#create`)
2. `DELETE /api/roles/:id` - deletes an existing role record (`roles#destroy`)
3. `GET /api/servers/:server_id/roles` - returns a collection of role records for a particular server (`roles#index`)

[Top](#top)

---

# BONUS

### `user_relationships` <a name="user_relationships" />
1. `POST /api/user_relationships` - creates a new user relationship based on the value of `relation` (`user_relationships#create`)
2. `DELETE /api/user_relationships/:user_relationships_id` - removes an existing relationship (`user_relationships#destroy`)

[Top](#top)

*NOTES*
* `user_relationships#create` will have logic to set the default `status` to `"Pending"` if `type` is `"Friend"` and `receiver` must confirm the `user_relationship` before status is changed to `"Confirmed"`.
* `user_relationships#create` will have logic to set the default `status` to `"Confirmed"` if `type` is `"Block"`.
* `user_relationships#destroy` will have logic to allow either user to destroy a record with `type = "Friend"`. Only the `initiator` will be able to destroy a record with `type = "Block"`.

### `mentions` <a name="mentions" />
1. `POST /api/mentions` - creates a new mention (`mentions#create`)
2. `DELETE /api/mentions` - removes an existing mention (`mentions#destroy`)
3. `GET /api/messages/:message_id/mentions` - fetches all mentions for a particular message (`mentions#index`)

*NOTES*
* Route #3 can also get the server, channel, or conversation data based on the data in message.

[Top](#top)
