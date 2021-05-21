# Users

## Register
* As a non-registered user, I want to be able to sign up for the website.
  * When I'm on the /auth page
  * I would like to be redirected to the home page after successfully registration
* I would like to see some preview content to decide whether to register or not
* I would like the website to inform me if something went wrong when trying to register, but keep the data populated so that I don't have to re-enter it.

## Log in
* After registering I want to be able to log in to the website through the /auth page.
* When the log in form is displayed I want to be able to:
  * enter my email and password to log in
  * use captcha to make me feel safe about bots not being in the website stealing information
  * log in using my google account
* When the log in form is displayed but my information fails to pass I want to be able to:
  * be notified what went wrong
  * have my data be populated

## Demo User
* As an unregistered user, I would like a way to have a demo user grant me the same privileges that a registered user would have.
* I would like to see a demo button next to the register and login buttons.
* As a demo user I would like to have the same privileges that a registered user has so that I can test the site and decide on wether I would want to create my own account.

# Photos

## Upload Photos
* As a logged in user, I want to be able to:
  * post photos when I'm on the /api/photos route.

## View photos
* As a logged in user I want to be able to:
  * View photos when I'm In the home page
  * View specific photos when I'm in the /api/photos/:id
  * View photos that belong to a specific tag
  
## Update a photo's info
* As a logged in user, I want to be able to:
  * 
