
## users
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
username        | string    | not null, indexed, unique
favorites       | integer   | foreign key
password_digest | string    | not null
session_token   | string    | not null, indexed, unique


***


## comments
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
body            | string    | not null
user_id         | integer   | not null, indexed, unique, foreign key
has_been_voted  | boolean   | checks current users voted on the comment
upvotes         | integer   | counter
downvotes       | integer   | counter
create_at       | integer   | not null
updated_at      | integer   | not null
parent_id       | integer   | indexed, unique, foreign key
gallery_id      | integer   | not null, indexed, unique, foreign key


## comments join
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
user_id         | integer   | not null, indexed
comment_id      | integer   | not null, indexed


***


## gallery
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
image_id        | integer   | not null, indexed, foreign key
user_id         | integer   | not null, indexed, unique, foreign key
tag_id          | integer   | not null, indexed, unique, foreign key
has_been_voted  | boolean   | checks current users voted on the comment
upvotes         | integer   | counter
downvotes       | integer   | counter
create_at       | integer   | not null
updated_at      | integer   | not null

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

## image join
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
image_id        | integer   | not null, indexed
gallery_id      | integer   | not null, indexed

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

## tags join
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
tag_id          | integer   | not null, indexed
gallery_id      | integer   | not null, indexed