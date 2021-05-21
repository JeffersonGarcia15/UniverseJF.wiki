## Users

* A user can sign up
  *  `POST /api/users`

## Session

* A user can log in or log out  
  * `POST /api/session`
  * `GET /api/session`
  * `DELETE /api/session`

## Photos

* A logged in user may view photo(s), add, edit title/description, delete photo/title/description on their account only.
  * `GET /api/photos`
  * `GET /api/photos/:id`
  * `POST /api/photos`
  * `PUT /api/photos/:id`
  * `DELETE /api/photos/:id`