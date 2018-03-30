## User
* GET  /api/users/:id - Fetches User Data when viewing a profile
* POST /api/users - Sign Up
* PATCH /api/users/:id - Changes favorites, upvote/downvote totals

***

## Gallery
* GET /api/galleries - Fetches relevant Galleries (Auto Fetches Images?) (Filtered)
* GET /api/galleries/:id - Fetches Single Gallery
* POST /api/galleries - Create Gallery, optional params for image id's
* PATCH /api/galleries/:id - Add image, tag, body, comment id; Changes upvote/downvote count
* DELETE /api/galleries/:id - Delete Gallery

***

## Comments
* GET /api/comments - Fetches relevant Comments for a gallery (Sent along with the gallery request itself?)
* GET /api/comments/:id - Fetches single Comment
* POST /api/comments - Creates a comment
* PATCH /api/comments/:id - Edits a Comment; changes upvote/downvote count
* DELETE /api/comments/:id - Deletes a comment. Leaves children comments. Content replaced with DELETED

***

## Images
* GET /api/images - Fetches relevant images
* GET /api/images/:id - Fetches single image
* DELETE /api/images/:id - Deletes an image
