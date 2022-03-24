# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Unauthenticated Users
Any unauthenticated user will be directed to the Login/Sign up Page
* `GET /api/login`
* `GET /api/signup`

## Authenticated Users
All authenticated users have access to the following routes:

### Channel
* Create a channel
  * `POST /api/channels`
* View an individual channel and its associated messages (see below)
  * `GET /api/channels/:id/`
* Edit an existing channel that belongs to the user
  * `PUT /api/channels/:id`
* Delete an existing channel that belongs to the user
  * `DELETE /api/channels/:id`

### Message
* Write a new message
  * `POST /api/messages/`
* View the messages associated with a channel
  * `GET /api/channels/:id/messages`
* Edit a message that was written by the user
  * `PUT /api/messages/:id`
* Delete a message that was written by the user
  * `DELETE /api/messages/:id`

### User
* Update their user image by uploading an image to AWS
  * `PUT /api/users/:id/image`
* Update their display name
  * `PUT /api/users/:id/display_name`