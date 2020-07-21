# Postgres Database Schema

***
## Users

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| username      | string      |   not null, indexed, unique |
| email | string      |  not null, indexed, unique   |
| birthday      | date | not null |
| password_digest      | string      |   not null |
| session_token | string      |    not null, indexed, unique |
| created_at      | datetime | not null |
| updated_at      | datetime      |   not null |

* Index on `username`, unique: true
* Index on `email`, unique: true
* Index on `sesion_token` unique: true

***

## Videos

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| video_url      | string      |   not null |
| description | string      |  optional   |
| counter      | integer | not null |
| uploader_id      | integer      |   not null, indexed, foreign key |
| created_at      | datetime | not null |
| updated_at      | datetime      |   not null |

* `uploader_id` references users
* Index on `uploader_id`

***

## Comments

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| body      | string      |   not null |
| author_id | integer      |  not null, indexed, foreign key   |
| video_id      | integer | not null, indexed, foreign key |
| created_at      | datetime | not null |
| updated_at      | datetime      |   not null |

* `author_id` references users
* `video_id` references videos
* Indexed on [`:author_id`, `:video_id`], unique: true

***

## Likes

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| user_id      | integer      |   not null, indexed, foreign key |
| likeable_id | integer      |  not null, indexed  |
| likeable_type      | string | not null, indexed |
| created_at      | datetime | not null |
| updated_at      | datetime      |   not null |

* `user_id` references users
* Index on [`:likeable_id`, `:likeable_type`]

## Followers

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| follower_id      | integer      |   not null, indexed, foreign key |
| followee_id | integer      |  not null, indexed, foreign key  |
| created_at      | datetime | not null |
| updated_at      | datetime      |   not null |

* `follower_id` references users
* `followee_id` references users
* Index on [`:follower_id`, `:followee_id`]