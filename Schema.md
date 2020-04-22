## `users`

|Column Name       | Data Type |        Details          |
|------------------|:---------:|------------------------:|
|`id`	           |integer    |not null, primary key    |
|`username`	   |string     |not null, indexed, unique|
|`email`.          |string     |not null, indexed, unique|
|`password_digest` |string     |not null                 |
|`session_token`   |string     |not null, indexed, unique|
|`created_at`	   |datetime   |not null                 |
|`updated_at`	   |datetime   |not null                 | 


## `servers`

|Column Name | Data Type |        Details               |
|------------|:---------:|-----------------------------:|
|`id`	     |integer    |not null, primary key         |
|`name`	     |string     |not null, indexed, unique     |
|`owner_id`  |integer    |not null, indexed, foreign key|
|`created_at`|datetime   |not null                      |
|`updated_at`|datetime   |not null                      | 

* `owner_id` references `users`

## `server_memberships`

|Column Name   | Data Type |        Details               |
|--------------|:---------:|-----------------------------:|
|`id`	       |integer    |not null, primary key         |
|`user_id`     |integer    |not null, indexed, foreign key|
|`server_id`   |integer    |not null, indexed, foreign key|
|`created_at`  |datetime   |not null                      |
|`updated_at`  |datetime   |not null                      |

* `user_id` references `users`
* `server_id` references `servers`

## `channels`

|Column Name | Data Type |        Details               |
|------------|:---------:|-----------------------------:|
|`id`	     |integer    |not null, primary key         |
|`name`      |string     |not null, indexed             |
|`server_id` |integer    |not null, indexed, foreign key|
|`created_at`|datetime   |not null                      |
|`updated_at`|datetime   |not null                      |

* `server_id` references `servers`

## `channels_messages`

|Column Name   | Data Type |        Details               |
|--------------|:---------:|-----------------------------:|
|`id`	       |integer    |not null, primary key         |
|`body`        |string     |not null                      |
|`channel_id`  |integer    |not null, indexed, foreign key|
|`server_id`   |integer    |not null, indexed, foreign key|
|`created_at`  |datetime   |not null                      |
|`updated_at`  |datetime   |not null                      |

* `channel_id` references `channels`
* `server_id` references `servers`

## `direct_messages`

|Column Name   | Data Type |        Details               |
|--------------|:---------:|-----------------------------:|
|`id`	       |integer    |not null, primary key         |
|`body`        |string     |not null                      |
|`author_id`   |integer    |not null, indexed, foreign key|
|`recipient_id`|integer    |not null, indexed, foreign key|
|`created_at`  |datetime   |not null                      |
|`updated_at`  |datetime   |not null                      |

* `author_id` and `recipient_id` reference `users`