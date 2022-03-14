# User-facing routes

## `/login`
This page displays a log in form
  * `GET /login`
  * `POST /login`
<br />

## `/signup`
This page displays a signup form.

  * `GET /signup`
  * `POST /signup`
<br />

## `/` the landing page
This is the landing page, which displays <<< cards for each category with a hyperlink to each category >>>, which then a user can click on to see the details of the cheatsheet. Every page will have a navigation bar with login/signup or logout buttons. 
   * `GET /`
<br />


## `/cheatsheets`
User clicked on a card and is taken to the cheatsheet detail of that particular one they clicked on. If they are the owner of the cheatsheet post they will see an edit and a delete button to that logged in user.
 * `GET /cheatsheets/:id`
 * `POST api/cheatsheets/:id`
 * `PUT api/cheatsheet/:id`
 * `DELETE api/cheatsheet/:id`
<br />

## `/cheatsheet/new`
This page displays a form with which a logged in user can craft a new cheatsheet, as well as a navigation bar with logout button.
  * `GET /questions/new` 
  * `POST /questions/new`
<br />




