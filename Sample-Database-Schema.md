## `users`
| Column Name | Data Type | Details |
|---|---|---|
| id | integer | not null, primary key |
| email | string | not null, indexed, unique |
| password_digest | string | not null|
| session_token | string | not null, indexed, unique |
| username | string | not null, indexed, unique |
| birth_date | date | not null |
| gender | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `email, unique: true`
* index on `username, unique: true`
* index on `session_token, unique: true`## 

## `songs`		
| column name |	datatype |details |
|---|---|---|
| id | integer | not null, primary key |
| song_title | string | not null, indexed |
| album_id | integer | not null, indexed, foreign key |
| created_at |	datetime | not null |
| updated_at | datetime	| not null |

* index on `song_title`
* `album_id` references `albums`, indexed

## `albums`
| column name |	datatype |	details |
|---|---|---|
| id | integer | not null, primary key |
| album_name | string | not null, indexed |
| artist_id | integer | not null, indexed, foreign key |
| created_at |	datetime | not null |
| updated_at | datetime	| not null |

* index on `album name`
* `artist_id` references `artists`, indexed

## `artists`
| column name |	datatype | details |
|---|---|---|
| id | integer | not null, primary key |
| artist_name | string | not null, indexed |
| created_at |	datetime | not null |
| updated_at | datetime	| not null |

* index on `artist name`

## `playlists`
| column name |	datatype |	details |
|---|---|---|
| id | integer | not null, primary key |
| playlist_title | string | not null, indexed |
| description | text | not null |
| author_id| integer | not null, indexed |
| created_at |	datetime | not null |
| updated_at | datetime	| not null |

* `author_id` references `users`, indexed
