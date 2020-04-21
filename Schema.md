## users

|Column Name     | Data Type |        Details          |
|----------------|:---------:|------------------------:|
|id	         |integer    |not null, primary key    |
|username	 |string     |not null, indexed, unique|
|email	         |string     |not null, indexed, unique|
|password_digest |string     |not null                 |
|session_token   |string     |not null, indexed, unique|
|created_at	 |datetime   |not null                 |
|updated_at	 |datetime   |not null                 | 

### users associations

## servers

|Column Name | Data Type |        Details               |
|------------|:---------:|-----------------------------:|
|id	     |integer    |not null, primary key         |
|name	     |string     |not null, indexed, unique     |
|owner_id    |integer    |not null, indexed, foreign key|
|created_at  |datetime   |not null                      |
|updated_at  |datetime   |not null                      | 

### servers associations

## server_memberships

|Column Name | Data Type |        Details               |
|------------|:---------:|-----------------------------:|
|id	     |integer    |not null, primary key         |
|user_id     |integer    |not null, indexed, foreign key|
|server_id   |integer    |not null, indexed, foreign key|
|created_at  |datetime   |not null                      |
|updated_at  |datetime   |not null                      |

### server_members associations

## channels

|Column Name | Data Type |        Details               |
|------------|:---------:|-----------------------------:|
|id	     |integer    |not null, primary key         |
|name        |string     |not null, indexed             |
|server_id   |integer    |not null, indexed, foreign key|
|created_at  |datetime   |not null                      |
|updated_at  |datetime   |not null                      |

### channels associations

## channels_messages

|Column Name | Data Type |        Details               |
|------------|:---------:|-----------------------------:|
|id	     |integer    |not null, primary key         |
|body        |string     |not null                      |
|channel_id  |integer    |not null, indexed, foreign key|
|server_id   |integer    |not null, indexed, foreign key|
|created_at  |datetime   |not null                      |
|updated_at  |datetime   |not null                      |

### channel_messages associations

## direct_messages

|Column Name  | Data Type |        Details               |
|-------------|:---------:|-----------------------------:|
|id	      |integer    |not null, primary key         |
|body         |string     |not null                      |
|author_id    |integer    |not null, indexed, foreign key|
|recipient_id |integer    |not null, indexed, foreign key|
|created_at   |datetime   |not null                      |
|updated_at   |datetime   |not null                      |

### direct_messages associations 



