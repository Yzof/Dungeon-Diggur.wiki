
## Users
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
username        | string    | not null, indexed, unique
password_digest | string    | not null
session_token   | string    | not null, indexed, unique

A User has many galleries and comments.

***


## Comments
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
body            | string    | not null
user_id         | integer   | not null, indexed, unique, foreign key
parent_id       | integer   | indexed, unique, foreign key
gallery_id      | integer   | not null, indexed, unique, foreign key
created_at       | integer   | not null
updated_at      | integer   | not null

A Comment has many children. A Comment belongs to a author(user), a gallery, and a possible parent(comment).

***


## Gallery
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
author_id       | integer   | not null, indexed, unique, foreign key
created_at       | integer   | not null
updated_at      | integer   | not null

A Gallery belongs to an author and it has many comments, tags, and images.

***


## Image
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
gallery_id      | integer   | not null, indexed, foreign key
image_url       | string    | not null,
created_at       | integer   | not null
updated_at      | integer   | not null

An Image belongs to a gallery.

***
## Votes
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
composite_id    | string    | not null, represents what the vote is associated to (gallery or comment)
vote_type       | string    | Indicates what type of vote the user has, either "up", "down", or null
user_id         | integer   | The identifier for who the vote belongs to
created_at      | integer   | not null
updated_at      | integer   | not null

This table represents the upvote/downvote data for our models.

***


## Tags
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
name            | string    | not null, unique
created_at       | integer   | not null

## Taggings
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
tag_id          | integer   | not null, unique
gallery_id      | integer   | not null, indexed
created_at      | integer   | not null

A tag belongs to many galleries.
