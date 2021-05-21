## `/`

This page displays the splash page

* `GET /`

## `/auth`

This page displays a login, register form and the ability to use a demo user all in one route

* `GET /auth`
* `POST /auth`

## `/logout`

* `POST /logout`

## `/explore`

This page displays photos shared from various users

* `GET /explore`

## `/users`

This page displays the user's profile

* `GET /users/:id`
* `GET /users/:id/photos`
* `GET /users/:id/albums`
* `PUT /users/edit/:id`
* `POST /users/edit/:id`

## `/photos`

This page displays the specified photo

* `GET /photos/:id`
* `POST /photos/:id`
* `POST /photos/:photoId/fave`
* `PUT /photos/:id`
* `DELETE /photos:id`
* `DELETE /photos/:photoId/fave`

## `/albums`

This page displays the specified album

* `GET /albums/:id`
* `POST /albums/:id`
* `PUT /albums/:id`
* `DELETE /albums:id`

## `/photos/tags`

* `GET /photos/tags/:tagId`
* `POST /photos/tags/:tagId`
* `PUT /photos/tags/:tagId`
* `DELETE /photos/tags/:tagId`

## `/users/:id`

* `POST /users/:id/follow`
* `DELETE /users/:id/follow`
