<a name="top"></a>
[Home](https://github.com/tfraczak/accord/wiki/) | [MVP-List](https://github.com/tfraczak/accord/wiki/MVP-List) | Schema | [Sample State](https://github.com/tfraczak/accord/wiki/Sample-State) | [Backend Routes](https://github.com/tfraczak/accord/wiki/Backend-Routes) | [Frontend Routes](https://github.com/tfraczak/accord/wiki/Frontend-Routes)

---

Table of Contents
1. [`users`](#users)
2. [`servers`](#servers)
3. [`channels`](#channels)
4. [`conversations`](#conversations)
5. [`memberships`](#memberships)
6. [`messages`](#messages)
7. [`roles`](#roles)
8. BONUS: [`user_relationships`](#user_relationships)
9. BONUS: [`mentions`](#mentions)

---

# PostgresQL Database Schema
# `users` <a name="users" />
| column name        | data type | details                      |
|--------------------|-----------|------------------------------|
| `id`               | integer   | not null, primary key        |
| `email`            | string    | not null, indexed, unique    |
| `username`         | string    | not null, limit: 16          |
| `username_id`      | integer   | not null                     |
| `password_digest`  | string    | not null                     |
| `session_token`    | string    | not null, indexed, unique    |
| `avatar_url`       | string    | default                      |
| `created_at`       | datetime  | not null                     |
| `updated_at`       | datetime  | not null                     |

### Database Constraints
* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `[username, username_id], unique: true`

### Validations
* validates presence of `email`, `password_digest`, `session_token`, `global_alias`, and `alias_id`
* validates uniqueness of `email` and `session_token`
* validates uniqueness of `username` in `{ scope: username_id }`
* validates a minimum length of 8 chars, and can be nil, for `password`

### Associations
* has many `owned_servers`
* has many `messages`
* has many `memberships, as: joinable, dependent: destroy`
* has many `joined_servers, through memberships, source_type: "Server"`
* has many `joined_conversations, through memberships, source_type: "Conversation"`
* has many `joined_channels, through joined_servers`
* has many `roles, as: roleable, dependent: destroy`
* has many `server_roles, through roles, source_type: "Server"`
* *BONUS:*
  * has many `mentions`
  * has many `mention_messages, through mentions`
  * has many `mentioned_by_users, through mentions`
  * has many `mention_servers, through mention_messages`
  * has many `mention_channels, through mention_messages`
  * has many `mention_conversations, through mention_messages`

### Other misc methods
* `#set_default_avatar` which sets a default avatar image upon creation if one isn't specified
* `#ensure_alias_id` ensures a unique `alias_id` will be assigned to a `User` instance before saving to the database
* BONUS:
   * `#friends` returns an array of `User` objects where the instance of `User` is referenced in `user_relationships` as `user1` or `user2` and `relation` is `"Friend"`
   * `#blocked_users` returns an array of `User` objects where the instance of `User` is referenced in `user_relationships` as `user1` or `user2` and `relation` is `"Block"`

[Top](#top)

---

# `servers` <a name="servers" />
| column name  | data type | details                                |
|--------------|-----------|----------------------------------------|
| `id`         | integer   | not null, primary key                  |
| `name`       | string    | not null, indexed                      |
| `image_url`  | string    | default                                |
| `owner_id`   | integer   | not null, foreign key                  |
| `created_at` | datetime  | not null                               |
| `updated_at` | datetime  | not null                               |

### Database Constraints
* index on `owner_id`
* `owner_id` references `users`

### Validations
* validates presence of `name`, and `owner_id`

### Associations
* has many `memberships, as: joinable, dependent: destroy`
* has many `members, through memberships, source: user`
* has many `channels`
* has many `roles, as: roleable, source_type: "Server"`
* has many `users_with_roles, through: roles`

### Other misc methods
* `#set_image` to set default image url if one isn't specified upon creation

[Top](#top)

---

# `channels` <a name="channels" />
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `name`       | string    | not null                       |
| `type`       | string    | not null, default              |
| `server_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

### Database Constraints
* `type` will be `"Text"` (BONUS: `type` can be `"Voice"` as well)
* `server_id` references `servers`
* index on `server_id`

### Validations
* validates presence of `name`, `type`, and `server_id`

### Associations
* belongs to `server`
* has many `members, through server`
* has many `messages, as: :messageable`

[Top](#top)

---

# `conversations` <a name="conversations" />
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
|`initiator_id`| integer   | not null, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

`coversations` will be used for direct messages between/among users

### Associations
* has many `messages, as: messageable`
* has many `memberships, as: joinable`
* has many `users, through memberships, source: user`
* belongs to `initiator, class: User`

[Top](#top)

---

# `memberships` <a name="memberships" />
| column name      | data type  | details               |
|------------------|------------|-----------------------|
| `id`             | integer    | not null, primary key |
| `user_id`        | string     | not null, indexed     |
| `local_username` | string     | can be null           |
| `joinable`       | references | polymorphic           |
| `created_at`     | datetime   | not null              |
| `updated_at`     | datetime   | not null              |

~*join table for `users` and `servers`/`conversations`*

### Database Constraints
* `user_id` references `users`
* index on `user_id`
* `joinable_id` may reference `servers` or `conversations`
* `joinable_type` may be `"Server"` or `"Conversation"`
* index on `[joinable_type, joinable_id, user_id], unique: true`

### Validations
* validates presence of `user_id`
* validates uniqueness of `user_id` in scope of `{ :joinable_id, :joinable_type }`

### Associations
* belongs to `user`
* belongs to `joinable, polymorphic: true`

[Top](#top)

---

# `messages` <a name="messages" />
| column name   | data type  | details                        |
|---------------|------------|--------------------------------|
| `id`          | integer    | not null, primary key          |
| `body`        | text       | not null                       |
| `author_id`   | integer    | not null, indexed, foreign key |
| `messageable` | references | not null, polymorphic          |
| `created_at`  | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |

### Database Constraints
* index on `author_id` and references `users`
* `messageable_id` may reference `conversations` or `channels`
* `messageable_type` may be `"Conversation"` or `"Channel"`
* index on `[messageable_id, messageable_type], unique: true`

### Validations
* validates presence of `body`, `author_id`, `messageable_id`, and `messageable_type`

### Associations
* belongs to `author`
* belongs to `messageable, polymorphic: true`

[Top](#top)

---

# `roles` <a name="roles" />
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `user_id`        | integer   | not null, foreign key |
| `ord`            | integer   | not null              |
| `roleable`       | references| not_null, polymorphic |
| `created_at`     | datetime  | not null              |
| `updated_at`     | datetime  | not null              |

*~join table for users who have roles in servers*\
\
`ord` refers to the hierarchy of the roles

### Validations
* `roleable_id` may reference `servers` or `conversations`
* `roleable_type` value may be `"Server"` or `"Conversation"`
* validates presence of `user_id`, `roleable_id`, and `roleable_type`

### Associations
* belongs to `user`
* belongs to `roleable, polymorphic: true`

[Top](#top)

---

# BONUS

# `user_relationships` <a name="user_relationships" />
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `initiator_id`| integer   | not null, foreign key |
| `receiver_id` | integer   | not null, foreign key |
| `relation`    | string    | not null              |
| `status`      | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

~*join table for many to many relationships between `users`*

### Database Constraints
* index on `[initiator_id, receiver_id], unique: true`

### Validations
* `relation` value to have inclusion in `["Friend", "Block"]`
* `status` value to have inclusion in `["Pending", "Confirmed"]`

### Associations
* belongs to `initiator_id` referencing `users`
* belongs to `receiver_id` referencing `users`

[Top](#top)

---

# `mentions` <a name="mentions" />
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `mentioner_id`| integer   | not null, foreign key |
| `mentionee_id`| integer   | not null, foreign key |
| `message_id`  | integer   | not null, foreign key |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

### Database Constraints
* `mentioner_id` references `users`
* `mentionee_id` references `users`
* `message_id` references `messages`

### Validations
* validates presence of `mentioner_id`, `mentionee_id`, and `message_id`

### Associations
* belongs to `mentioner` referencing `users`
* belongs to `mentionee` referencing `users`
* belongs to `message`

[Top](#top)

---