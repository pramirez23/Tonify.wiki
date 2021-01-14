## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `birthday`        | date      | not null                  |
| `gender`          | string    | not null                  |
| `country`         | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `songs`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `album_id`    | integer   | not null, indexed, foreign key |
| `title`       | string    | not null, indexed              |
| `track_num`   | integer   | not null                       |
| `explicit`    | boolean   | not null                       |
| `duration`    | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

// `duration` is the duration of a song in seconds

* index on `title`
* `album_id` references `albums`

* index on `album_id`
* Each song `has_many` likes `as: :likable`

## `albums`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `artist_id`   | integer   | not null, indexed, foreign key |
| `title`       | string    | not null, indexed              |
| `year`        | integer   | not null                       |
| `single`      | boolean   | not null                       |
| `genre`       | string    | not null                       |
| `duration`    | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

// `duration` is the duration of a song in seconds

* index on `title`
* `artist_id` references `artists`
* index on `artist_id`
* Each album `has_many` likes `as: :likable`

## `artists`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `bio`         | text      |                       |
| `verified`    | boolean   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `name`
* Each artist `has_many` songs through the `albums` table
* Each artist `has_many` likes `as: :likable`

## `likes`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, indexed, foreign key |
| `likable_id`   | integer   | not null, indexed, foreign key |
| `likable_type` | string    | not null, indexed              |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

// `likes` will have polymorphic associations because they can belong to different types of models

* `likes` will belong to `likable, polymorphic: true`
* `likable_id` references `likes` that belong to `songs`, `albums`, `artists`, and `playlists`
* `user_id` references `users`
* `likable_type` references name of model that the like belongs to
* index on `likable_id`
* index on `likable_type`

## `playlists`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `name`        | string    | not null, indexed              |
| `private`     | boolean   | not null                       |
| `description` | text      |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references `users`
* index on `name`
* Each playlist `has_many` likes `as: :likable`
* `playlists` will have many `songs` through `playlist_songs`

## `playlist_songs`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, indexed, primary key |
| `playlist_id` | integer   | not null, indexed, foreign key |
| `song_id `    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

// Join table of `playlists` and `songs`

* `playlist_id` references `playlists`
* `song_id` references `songs`

