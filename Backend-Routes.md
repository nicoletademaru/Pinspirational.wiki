[Back to Home page](https://github.com/nicoletademaru/Pinterest-FSP/wiki)

## HTML 
* `GET /` `StaticPagesController#root`

## Users
* `GET /api/users/:id` - returns users information only
* `POST /api/users` - create user
* `PATCH /api/users/:id` - update user

## Session
* `POST /api/sessions` - login
* `DELETE /api/session` - logout

## Pinboards 
* `GET /api/pinboards` - return all pinboards
* `GET /api/pinboards/:id` - returns pinboard and associated pins
* `POST /api/pinboards` - create a pinboard
* `PATCH /api/pinboards/:id` - edit a pinboard
* `DELETE /api/pinboards` - delete a pinboard

## Pins
* `GET /api/pinboards` - returns all pins
* `GET /api/pinboards/:id` - returns a pin
* `POST /api/pinboards` - create a pin
* `PATCH /api/pinboards/:id` - edit a pin
* `DELETE /api/pinboards` - delete a pin

## Follows
* `POST /api/users/:user_id/follows` - follow user
* `DELETE /api/follow/:id` - unfollow user
