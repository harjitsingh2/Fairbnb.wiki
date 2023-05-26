# Postgres Database Schema

## `users`
|column name   |data type   |details   |
|---|---|---|
|id   |bigint   |not null, primary key   | 
|email   |string   |not null, indexed, unique   |
|first_name   |string   |not null   |
|last_name   |string   |not null   |
|password_digest   |string   |not null   |
|session_token   |string   |not null, indexed, unique   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |


## `listings`
|column name   |data type   |details   |
|---|---|---|
|id   |bigint   |not null, primary key   | 
|address   |string   |not null, unique   |
|price   |decimal   |not null   |
|availability   |date   |not null   |
|host_id   |integer   |not null, indexed, foreign key   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |


## `reservations`
|column name   |data type   |details   |
|---|---|---|
|id   |bigint   |not null, primary key   | 
|listing_id   |integer   |not null, foreign key   |
|guest_id   |integer   |not null, foreign key   |
|host_id   |integer   |not null, foreign key   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |


## `reviews`
|column name   |data type   |details   |
|---|---|---|
|id   |bigint   |not null, primary key   | 
|listing_id   |integer   |not null, foreign key   |
|reviewer_id   |integer   |not null, foreign key   |
|review   |text   |not null   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |