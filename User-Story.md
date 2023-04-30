# User Stories

## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my email, username, first name, last name, location, date of birth, gender, profile picture and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the `/login` page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I want there to be two different demo user buttons, one as the main user to do all the tests, such as scheduling a meet up or adding a friend
      - another to demo the status upon accepting or declining the first demo user. We can call it demo1 for the main user and demo2 for the second.
        - I want to be able to test these functionalities without having to enter credentials.
    <!-- - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials. -->

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to a page displaying recent FauxTweets.
      - So that I can easily log out to keep my information secure.

## LetsHang!

### Splash Page
- When I am logged out, I can only view `/` page, which is the location
- I will be directed to sign in or sign up
- If I scroll down, I will see the about me along with other information

### Viewing Locations

- As a logged in user, I want to be able to view all the locations and all the users that are located in that location

- When I'm on the `/home` page:
    - I can view all locations and the user count that are located in that location
   

- As a logged in user, I want to be able to click on the locations cards/images to lead me to a page that shows all profiles of other users that go to that location.

  - When I'm on the `/location/:id` page:
- As a logged in user, I want to be able to see all users profile pictures with their first/last name.
    - I can click on their username/profile picture to open a modal, which allows me to schedule meetings and/or add them as a friend.

### Schedule/create a meet up time
- When clicked, a modal will pop up a form which allows user to fill out time and date to meet up with the other user.
- The other user will then get a notification to accept or deny the request.
- If user already has a scheduled meetup, "hang out" button will be disabled
    - I cannot choose a past date.
    - I cannot choose a time past 11pm.
    - I cannot choose a time before 6am.
    - I cannot make a scheduling if it conflicts with another users scheduling.


### Manage profile page
- When I'm on the `/current` page:
- On the user's profile page, there will be an edit button which allows the user to edit the times of when to meet up
- There will also be a delete button as well.


### Edit a meet up time
- When im on the `/current` page:
- When edit button is pressed, a modal form with preloaded data will appear.
- Either user can edit the meeting form, and when edited, will notify the other user to accept or deny the changes.
    - I cannot choose a past date.


### Delete a meet up
- When I'm on the `/current` page:
- If button is clicked, a modal will pop up to confirm deletion a long with a textarea.
- Either user can choose to delete the scheduled meet up and choose to leave a reason why.

### Notifications
- When a scheduling is made, I want to see a notification appear on the user who I made a scheduling with.
- When they accept or decline the invite, the notification will be deleted.
- Same functionality for friend request as well.

### Adding a friend 
  - When I'm on the `/user/:id` page:
  - When add friend button is pressed,  the other user will get a notification to accept, deny, or blacklist the request.
  - The button will be changed from "add friend" to "pending". If pressed again, it will retract the notification to the other user.
  - If accepted by other user, Button will be disabled, and be changed to "Friend!"

### Deleting a friend 

 - As a logged in user, I can choose to unfriend them/delete them on my profile page.

