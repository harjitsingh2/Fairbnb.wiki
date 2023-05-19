# Postgres Database Schema

## `users`
|column name   |data type   |details   |
|---|---|---|
|id   |bigint   |not null, primary key   | 
|username   |string   |not null, indexed, unique   |
|email   |string   |not null, indexed, unique   |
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
|host_id   |bigint   |not null, indexed, foreign key   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |


## `reservations`


## `reviews`