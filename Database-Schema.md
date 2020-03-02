## Database Schema


### `users`
|   column_name   | data_type |             details            |
|:---------------:|:---------:|:------------------------------:|
|id               |integer    |not null, primary key           |
|username         |string     |not null, unique                |
|formal_name      |string     |                                |
|email            |string     |indexed, not null, unique       |
|password_digest  |string     |not null                        |
|session_token    |string     |not null, indexed, unique       |
|timestamps       |datetime   |not null                        |

* has_many association with channels and direct messages

***




### `channels`
| column_name | data_type | details                              |
|-------------|-----------|--------------------------------------|
| id          | integer   | not null, primary key                |
| name        | string    | not null                             |
| description | string    |                                      |
| admin_id    | integer   | not null, foreign key, indexed       |
| is_dm       | boolean   | not null                             |
| is_private  | boolean   | not null                             |
| timestamps  | datetime  | not null                             |

* `admin_id` refers to the creator of the channel
* `is_dm` refers to boolean noting if the channel is a direct message between 2 users
* `is_private` refers to boolean noting if channel has been set to private

***



### `messages`
| column_name      | data_type | details                 |
|------------------|-----------|-------------------------|
| id               | integer   | primary key, not null   |
| user_id          | integer   | foreign key, not null   |
| parent_id        | string    | foreign key             |
| body             | text      | not null                |
| channel_id       | integer   | foreign key             |
| timestamps       | datetime  | not null                |

* `user_id` refers to the user who authored the message
* `parent_id` refers to a parent message primary key if the message is part of a thread
* `channel_id` refers to which channel the message belongs to

***


### `memberships`
| column_name    | data_type | details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary key          |
| user_id        | integer   | not null, indexed, foreign key |
| channel_id     | integer   | not null, indexed, foreign_key |
| timestamps     | datetime  | not null                       |

* memberships is a joins table that allows us to keep track of what users are following which channels and direct messages through the `user_id`
* `channel_id` refers to the channel the user is a member of