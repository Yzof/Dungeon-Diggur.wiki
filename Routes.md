## User
* GET  /api/users/:id - Fetches User Data when viewing a profile
* POST /api/users - Sign Up

***

## Gallery
* GET /api/galleries - Fetches relevant Galleries (Auto Fetches Images?) (Filtered)
* GET /api/galleries/:id - Fetches Single Gallery
* POST /api/galleries - Create Gallery, optional params for image id's
* PATCH /api/galleries/:id - Add image, tag, body, comment id; Changes upvote/downvote count
* DELETE /api/galleries/:id - Delete Gallery

During the Gallery get request, both the comments and the images are retrieved as well. 

***

## Comments
* POST /api/comments - Creates a comment
* PATCH /api/comments/:id - Edits a Comment;
* DELETE /api/comments/:id - Deletes a comment. Leaves children comments. Content replaced with DELETED

***

## Images
* DELETE /api/images/:id - Deletes an image

***

## Likes(upvotes/downvotes)
* POST /api/likes/ - Creates a vote
* PATCH /api/likes/:id - Changes a vote
* DELETE /api/likes/:id - Removes a vote
