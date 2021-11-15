[Back to Home page](https://github.com/nicoletademaru/Pinterest-FSP/wiki)

# Postgres Database Schema

## `users`

| column name | data type | details |  
|-------------|-----------|---------|
|`id`|  integer |  not null, primary key |  
| `username` | string  |  not null, indexed, unique | 
| `email` | string | not null, indexed, unique  |  
| `password_digest` | string | not null |  
| `session_token` | string | not null, indexed, unique  |
| `created_at` | datetime | not null|   
| `updated_at` | datetime | not null |   

- index on `username. unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `pins`

| column name | data type | details |  
|-------------|-----------|---------|
|`id`|  integer |  not null, primary key |  
| `title` | string |  not null | 
| `media` | binary |  not null | 
| `category` | string | not null, indexed, unique  |  
| `description` | string |  |  
| `author_id` | integer | not null, foreign key  |
| `pinboard_id` | integer | not null, foreign key  |
| `created_at` | datetime | not null|   
| `updated_at` | datetime | not null | 

- `author_id` references `users`
- `pinboard_id` references `pinboards`
- index on `category, unique: true`

## `pinboards`
| column name | data type | details |  
|-------------|-----------|---------|
|`id`|  integer |  not null, primary key |  
| `title` | string |  not null | 
| `user_id` | integer |  not null, foreign key | 
| `created_at` | datetime | not null|   
| `updated_at` | datetime | not null | 

- `user_id` references `users`
- index on `user_id`

## `follows`
| column name | data type | details |  
|-------------|-----------|---------|
|`id`|  integer |  not null, primary key |  
| `follwer_id` | integer |  not null, foreign key | 
| `followee_id` | integer |  not null, foreign key | 
| `created_at` | datetime | not null|   
| `updated_at` | datetime | not null | 
- `follower_id` references `users`
- `followee_id` references `users`
- index on `follower_id`
- index on `followee_id`

## `likes`
| column name | data type | details |  
|-------------|-----------|---------|
|`id`|  integer |  not null, primary key |  
| `liker_id` | integer |  not null, foreign key | 
| `pin_id` | integer |  not null, foreign key | 
| `created_at` | datetime | not null|   
| `updated_at` | datetime | not null | 

- `liker_id` references `users`
- `pin_id` references `pins`
- index on `liker_id`
- index on `pin_id`

## `pinnings`
| column name | data type | details |  
|-------------|-----------|---------|
|`id`|  integer |  not null, primary key |  
| `pin_id` | integer |  not null, foreign key | 
| `pinboard_id` | integer |  not null, foreign key | 
| `created_at` | datetime | not null|   
| `updated_at` | datetime | not null | 

- `pin_id` references `pins`
- `pinboard_id` references `pins`
- index on `pin_id`
- index on `pinboard_id`
