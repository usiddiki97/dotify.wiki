## Users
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

## Songs		
| column name |	datatype |details |
|---|---|---|
| song | string | not null, indexed |
| album_id | integer | not null, indexed |
| artist_id | integer | not null, indexed |
| created_at |	datetime | not null |
| updated_at | datetime	| not null |

## Albums
| column name |	datatype |	details |
|---|---|---|
| album | string | not null, indexed |
| song_id | integer | not null, indexed |
| artist_id | integer | not null, indexed |
| created_at |	datetime | not null |
| updated_at | datetime	| not null |

## Artist
| column name |	datatype |	details |
|---|---|---|
| artist | string | not null, indexed |
| song_id | integer | not null, indexed |
| album_id | integer | not null, indexed |
| created_at |	datetime | not null |
| updated_at | datetime	| not null |

## Playlist
| column name |	datatype |	details |
|---|---|---|
| playlist | string | not null, indexed |
| user_id| integer | not null, indexed |
| created_at |	datetime | not null |
| updated_at | datetime	| not null |
