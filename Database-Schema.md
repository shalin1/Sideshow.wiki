# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |             
| `last_name`       | string    | not null                  |             
| `emails_opt_in`   | boolean   | not null, default: true   |             
| `profile_photo`   | string    | not null                  |             
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* add index on username
* has_many tickets
* has_many bookmarks

## `events`
|column name             |data type     |details                       |
| ---------------------- | ------------ | ---------------------------- |
|`id`                    |integer       |not null, primary key         |
|`venue_id`              |integer       |not null, indexed, foreign key|
|`organizer_id`          |integer       |not null, indexed, foreign key|
|`title`                 |string        |not null                      |
|`event_start`           |datetime      |not null                      |
|`event_end`             |datetime      |not null                      |
|`description`           |string        |not null                      |
|`hero_image`            |string        |not null                      |
|'venue_name'            |string        |not null                      |
|'venue_address'         |string        |not null                      |
|`ticket_price`          |decimal       |not null                      |
|`tickets_available`     |integer       |not null                      |
|`created_at`            |datetime      |not null                      |
|`updated_at`            |datetime      |not null                      |  

* has_many tickets
* has_many bookmarks
* has_many event_categories

## `tickets`
|column name             |data type     |details                       |
| ---------------------- | ------------ | ---------------------------- |
|`id`                    |integer       |not null, primary key         |
|`event_id`              |integer       |not null, foreign key         |
|`ticket_holder_id`      |integer       |not null, foreign key         |

## `bookmarks`
|column name             |data type     |details                       |
| ---------------------- | ------------ | ---------------------------- |
|`id`                    |integer       |not null, primary key         |
|`event_id`              |integer       |not null, foreign key         |
|`user_id`               |integer       |not null, foreign key         |

## `category_memberships`
|column name             |data type     |details                       |
| ---------------------- | ------------ | ---------------------------- |
|`id`                    |integer       |not null, primary key         |
|`event_id`              |integer       |not null, foreign key         |
|`category_id`           |integer       |not null, foreign key         |

## `categories`
|column name             |data type     |details                       |
| ---------------------- | ------------ | ---------------------------- |
|`id`                    |integer       |not null, primary key         |
|`name`                  |string        |not null                      |
|`hero_image`            |string        |not null                      |
