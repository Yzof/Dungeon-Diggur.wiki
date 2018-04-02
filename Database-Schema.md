
## users
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
username        | string    | not null, indexed, unique
password_digest | string    | not null
session_token   | string    | not null, indexed, unique

A User has many galleries, comments, and favorites.

***


## comments
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
body            | string    | not null
has_been_voted  | boolean   | checks current users voted on the comment
upvotes         | integer   | counter
downvotes       | integer   | counter
user_id         | integer   | not null, indexed, unique, foreign key
parent_id       | integer   | indexed, unique, foreign key
child_id        | integer   | indexed, unique, foreign key
gallery_id      | integer   | not null, indexed, unique, foreign key
create_at       | integer   | not null
updated_at      | integer   | not null

A Comment has many children. A Comment belongs to a author(user), a gallery, and a parent(comment).

## comments join
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
user_id         | integer   | not null, indexed
comment_id      | integer   | not null, indexed

## comment-chain join
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
parent_id         | integer   | not null, indexed
child_id      | integer   | not null, indexed

***


## gallery
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
image_id        | integer   | not null, indexed, foreign key
author_id       | integer   | not null, indexed, unique, foreign key
favored_id      | integer   | foreign key
tag_id          | integer   | not null, indexed, unique, foreign key
has_been_voted  | boolean   | checks current users voted on the comment
upvotes         | integer   | counter
downvotes       | integer   | counter
create_at       | integer   | not null
updated_at      | integer   | not null

A Gallery belongs to an author, and a favored(user). A Gallery has many comments, tags, and images.
## Aaron, whats a word for the person who does the favoring?

## gallery join
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
user_id         | integer   | not null, indexed
gallery_id      | integer   | not null, indexed


***


## image
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
gallery_id      | integer   | not null, indexed, foreign key
user_id         | integer   | not null, indexed, unique, foreign key
image_url       | string    | not null,
create_at       | integer   | not null
updated_at      | integer   | not null

An Image belongs to a gallery and a user.

## image join
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
image_id        | integer   | not null, indexed
gallery_id      | integer   | not null, indexed

## Aaron Should I include the user who owns the image in this table as well?

***
## favorites join
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
user_id         | integer   | not null, indexed
gallery_id      | integer   | not null, indexed


***


## tags
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
name            | string    | not null, unique
gallery_id      | integer   | not null, indexed
create_at       | integer   | not null

A tag belongs to many galleries.

## tags join
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
tag_id          | integer   | not null, indexed
gallery_id      | integer   | not null, indexed