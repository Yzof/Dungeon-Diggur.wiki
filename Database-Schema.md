
## Users
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
username        | string    | not null, indexed, unique
password_digest | string    | not null
session_token   | string    | not null, indexed, unique

A User has many galleries, comments, and favorites.

***


## Comments
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
body            | string    | not null
user_id         | integer   | not null, indexed, unique, foreign key
parent_id       | integer   | indexed, unique, foreign key
child_id        | integer   | indexed, unique, foreign key
gallery_id      | integer   | not null, indexed, unique, foreign key
create_at       | integer   | not null
updated_at      | integer   | not null

A Comment has many children. A Comment belongs to a author(user), a gallery, and a parent(comment).

***


## Gallery
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
image_id        | integer   | not null, indexed, foreign key
author_id       | integer   | not null, indexed, unique, foreign key
tag_id          | integer   | not null, indexed, unique, foreign key
create_at       | integer   | not null
updated_at      | integer   | not null

A Gallery belongs to an author and it has many comments, tags, and images.

***


## Image
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
gallery_id      | integer   | not null, indexed, foreign key
user_id         | integer   | not null, indexed, unique, foreign key
image_url       | string    | not null,
create_at       | integer   | not null
updated_at      | integer   | not null

An Image belongs to a gallery and a user.

***
## Votes
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
target_type     | integer   | not null, either "comment" or "gallery"
target_id       | integer   | not null, indexed
current_user_liked| boolean | not null, indicates if the Current User has voted
upvotes         | integer   | counter
downvotes       | integer   | counter

This table represents the upvote/downvote data for our models.

***


## Taggings
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
name            | string    | not null, unique
gallery_id      | integer   | not null, indexed
create_at       | integer   | not null

A tag belongs to many galleries.
