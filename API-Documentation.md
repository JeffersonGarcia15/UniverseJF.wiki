## Users

* A user can sign up
  * `POST /api/users`

## Session

* A user can log in or log out  
  * `POST /api/session`
  * `GET /api/session`
  * `DELETE /api/session`

## Photos

* A logged in user may view photo(s), add, edit title/description, delete photo/title/description on their account only, and search for photo by tagId
  * `GET /api/photos`
  * `GET /api/photos/:id`
  * `GET /api/photos/:tagId`
  * `POST /api/photos`
  * `PUT /api/photos/:id`
  * `DELETE /api/photos/:id`

## Albums

* A logged in user may view album(s) including someone else's album(s), add, edit title/description, delete photo/title/description on their account only.
  * `GET /api/albums`
  * `GET /api/users/:id/albums`
  * `GET /api/albums/:id`
  * `POST /api/albums`
  * `POST /api/users/:id/albums`
  * `PUT /api/albums/:id`
  * `DELETE /api/albums/:id`

## Comments

* A logged in user may add, edit, delete their comments only
  * `POST /api/photos/:id/comment`
  * `PUT /api/comment/:id`
  * `DELETE /api/comment/:id`

## Tags

* A logged in user may add, edit, delete their tags added to their photos, and get photos by tag
  * `POST /api/photos/:id/tag`
  * `PUT /api/tag/:id`
  * `DELETE /api/tag.:id`

## Followers

* A logged in user may follow, or unfollow one user 
  * `POST /api/user/:id/follow`
  * `DELETE /api/user/:id/follow`

## Faves

* A logged in user may like fave/like a photo or remove the fave/like from a photo
  * `POST /api/photos/:id/fave`
  * `DELETE /api/photos/:id/unfave`