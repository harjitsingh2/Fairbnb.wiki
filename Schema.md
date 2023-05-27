# Postgres Database Schema

## `users`
|column name   |data type   |details   |
|---|---|---|
|`id`   |bigint   |not null, primary key   | 
|`email`   |string   |not null, indexed, unique   |
|`first_name`   |string   |not null   |
|`last_name`   |string   |not null   |
|`password_digest`   |string   |not null   |
|`session_token`   |string   |not null, indexed, unique   |
|`created_at`   |datetime   |not null   |
|`updated_at`   |datetime   |not null   |
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many listings`
* `has_many reservations`
* `has_many reviews`


## `listings`
|column name   |data type   |details   |
|---|---|---|
|`id`   |bigint   |not null, primary key   | 
|`address_line_1`   |string   |not null   |
|`address_line_2`   |string   |not null, default:""   |
|`city`   |string   |not null  |
|`state`   |string   |not null  |
|`zip_code`   |integer   |not null  |
|`title`   |string   |not null  |
|`description`   |text   |not null  |
|`category`   |text   |not null  |
|`amenities`   |string   |not null  |
|`price`   |float   |not null   |
|`num_bedrooms`   |integer   |not null  |
|`num_beds`   |integer   |not null  |
|`num_bathrooms`   |integer   |not null  |
|`availability`   |date   |not null   |
|`latitude`   |float   |not null   |
|`longitude`   |float   |not null   |
|`host_id`   |integer   |not null, indexed, foreign key   |
|`created_at`   |datetime   |not null   |
|`updated_at`   |datetime   |not null   |


## `reservations`
|column name   |data type   |details   |
|---|---|---|
|`id`   |bigint   |not null, primary key   | 
|`listing_id`   |integer   |not null, foreign key   |
|`guest_id`   |integer   |not null, foreign key   |
|`num_guests`   |integer   |not null   |
|`total_price`   |float   |not null   |
|`start_date`   |datetime   |not null   |
|`end_date`   |datetime   |not null   |
|`created_at`   |datetime   |not null   |
|`updated_at`   |datetime   |not null   |


## `reviews`
|column name   |data type   |details   |
|---|---|---|
|`id`   |bigint   |not null, primary key   | 
|`listing_id`   |integer   |not null, foreign key   |
|`reviewer_id`   |integer   |not null, foreign key   |
|`body`   |text   |not null   |
|`rating`   |integer   |not null   |
|`cleanliness`   |integer   |not null   |
|`communication`   |integer   |not null   |
|`check-in`   |integer   |not null   |
|`accuracy`   |integer   |not null   |
|`location`   |integer   |not null   |
|`value`   |integer   |not null   |
|`created_at`   |datetime   |not null   |
|`updated_at`   |datetime   |not null   |