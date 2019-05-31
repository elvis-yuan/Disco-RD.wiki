# Database Schema  

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `user_icon` | string | optional |
| `email`           | string    | not null, indexed, unique |        
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`  
+ index on `email, unique: true`  
+ index on `session_token, unique: true`  

## `user_server_connections`
| column name       | data type | details                         |
|:------------------|:---------:|:--------------------------------|
| `id`              | integer   | not null, primary key           |
| `user_id`         | integer   | not null, indexed, foreign key  |
| `user_alias`      | string    | optional                        |
| `server_id`       | integer   | not null, indexed, foreign key  |
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |

+ index on `user_id` reference `users`  
+ index on `server_id` reference `servers`  
+ index on `[:user_id, :server_id], unique: true`  

## `friends_connections`
| column name       | data type | details                         |
|:------------------|:---------:|:--------------------------------|
| `id`              | integer   | not null, primary key           |
| `user_id`         | integer   | not null, indexed, foreign key  |
| `friend_id`       | integer   | not null, indexed, foreign key  |
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |
  
+ index on `user_id` reference `users`  
+ index on `friend_id` reference `users`  
+ index on `[:user_id, :friend_id], unique: true`  

## `servers`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `admin_id`           | integer   | not null, indexed, foreign key |
| `invitation_code`    | string    | not null, indexed              |
| `icon_url`           | string    | optional                       |
| `public`             | boolean   | not null, default: true        |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `admin_id` references `users`  
+ index on `admin_id`
+ index on `invitation_code` 
  
## `channels`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `server_id`       | integer   | not null, indexed, foreign key |         
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `server_id` references `servers`    
+ index on `server_id`  


## `messages`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | string    | not null
| `user_id`         | integer   | not null, indexed, foreign key |
| `channel_id`      | integer   | not null, indexed, foreign key |         
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `channel_id` reference `channels`
+ index on `user_id` reference `users`
