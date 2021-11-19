[Back to Home page](https://github.com/nicoletademaru/Pinterest-FSP/wiki)

## HTML 
* `GET /` `StaticPagesController#root`

## Users
* `GET /api/users/:id` - display users information only
* `POST /api/users` - create user
* `PATCH /api/users/:id` - update user

## Session
* `POST /api/sessions` - login
* `DELETE /api/session` - logout

## Pinboards 
* `GET /api/pinboards` - displays all pinboards
* `GET /api/pinboards/:id` - displays pinboard and associated pins
* `POST /api/pinboards` - create a pinboard
* `PATCH /api/pinboards/:id` - edit a pinboard
* `DELETE /api/pinboards` - delete a pinboard

## Pins
* `GET /api/pinboards` - displays all pins
* `GET /api/pinboards/:id` - displays a pin
* `POST /api/pinboards` - create a pin
* `PATCH /api/pinboards/:id` - edit a pin
* `DELETE /api/pinboards` - delete a pin

## Follows
* `POST /api/users/:user_id/follows` - follow user
* `DELETE /api/follow/:id` - unfollow user
