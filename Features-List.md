# Feature List

Lets Hang is a web application built to connect climbers together and help them send past their  limits!

## 0. User - login, log out, demo login, marnie login (for notifications testing)
* Users can sign up, log in, log out, and delete account
* Users can use a demo account to explore the features on the site
* Users can only view the home page if logged out since they must be 18 years of age or older
* Logged out users are redirected to the home page

## 1. Scheduling - Read, Create, Edit, Delete (Main full Crud)
* Users can create a scheduling with another user at the 'api/location/locationId' page.
* Users can view all scheduling on their 'api/current' page.
* Users can edit their schedulings on the current users page.
* Users can delete their schedulings on the current users page.

## 2. Notifications - Read, Create, Delete (Partial Crud)
* Notifications are created when a user creates a scheduling.
* When schedules are created, the recipient will receive a notification on their navbar.
* When the notification bell is clicked, the recipient can choose to accept or decline the scheduling, which will delete the notification.

## 3. About - Read, Create, Edit, Delete (Full Crud)
* When a user is created, an "about me' text area is created. 
* Users can view this in their "api/current" page.
* Users can also edit their 'about me' on the current page.
* Users can choose to delete their account, which deletes the about me along with it. 

## 4. Add Friend - Read, Create, Delete (Partial Crud)
* When a user presses "Add Friend" button, a friend request is created.
* Users can view their friends in their profile page.
* Users can choose to delete a specific friend.
