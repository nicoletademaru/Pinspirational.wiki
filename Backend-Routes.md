[Back to Home page](https://github.com/nicoletademaru/Pinterest-FSP/wiki)

## HTML 
* `GET /` `StaticPagesController#root`

## Users
* `GET /api/users/:user_id` - returns users information only
* `POST /api/users` - create user
* `PATCH /api/users/:user_id` - update user

## Session
* `POST /api/sessions` - login
* `DELETE /api/session` - logout

## Pinboards 
* `GET /api/pinboards` - return all pinboards
* `GET /api/pinboards/:pinboard_id/pins` - returns pinboard and associated pins
* `POST /api/pinboards` - create a pinboard
* `PATCH /api/pinboards/:pinboard_id` - edit a pinboard
* `DELETE /api/pinboards` - delete a pinboard

## Pins
* `GET /api/pins` - returns all pins
* `GET /api/pins/:pin_id` - returns a pin
* `POST /api/pins` - create a pin
* `PATCH /api/pins/:pin_id` - edit a pin
* `DELETE /api/pins` - delete a pin

## Follows
* `POST /api/users/:user_id/follows` - follow user
* `DELETE /api/users/:user_id/follows` - unfollow user
