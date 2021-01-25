# Login

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

Questions

- Will the user enter a username or an email address to login?
  - User will login via username and password
- What routes should we use for login?
  - User will login via /login route
- Where should the user be redirected after login?
  - User will be redirected to the /splash
- What happens if the user doesn't exist yet?
  - Display the message "Invalid Login, please try again."
- What happens if the user enters the wrong password?
  - Display the message "Invalid Login please try again."
- Should logging in use session-based or use token-based authentication?
  - We will use token-based auth for now

Acceptance Criteria

- Given that I'm a logged-out user and
  When I'm on the /login route, then there will be a login form with an email and password field and a "Login" button to submit the form.
- When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button, at the top of the form, I will see a red message Invalid Login please try again.
- When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button, at the top of the form, I will see a red message Invalid Login please try again.
- When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button, I will be redirected to the homepage at the / route.
- Given that I am a logged-in user, when I refresh the homepage at the / route, then I will still be logged in
- Given that I am a logged-out user, when I try to navigate to the homepage at the /splash route, then I will be redirected to the /login route

# Signup

- As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access all features of the site.

Questions

- Will the user enter a username and an email address to signup?
  - The user will enter a username and email for signup.
- Will we confirm their password during signup?
  - Yes the user will confirm their password.
- What routes should we use for signup?
  - We will use the /sign-up route
- Where should the user be redirected after signup?
  - The user will be redirected to the preferences page
- What happens if the user with the username or email already exists?
  - The user will be prompted to try a different email and username.
- What happens if the user enters the wrong password confirmation?
  - A message will be displayed that says "passwords do not match."

Acceptance Criteria

- Given that I'm a user who has not signed up yet and when I'm on the /signup route, then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.
- When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button, then at the top of the form, I will see a red message "User with that email or username already exists".
- When I try to fill out the form with a password shorter than 8 characters, without an letter, without a number and press Enter or press the "Sign Up" button then at the top of the form, I will see a red message "Invalid password".
- When I try to confirm my password, and the passwords do not match, I will see "Passwords do not match"
- When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button, then I will be redirected to the preferences page at the /preferences route.
- Given that I am a user that just signed up when I fill out my preferences I am redirected to the dashboard page at /dashboard/:userid

# Demo User

As a first-time user who just wants to demo GoodEats, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access GoodEats without having to go through the trouble of creating a new account.

Questions

- Will the demo user need to enter any information to use the site?
  - The demo user will not to to enter any information to preview the site.
- What will be available to the demo user when testing the site?
  - All functionality will be available to the demo user to use
- How many times can I be a demo user?
  - There is no limit to the number of times a user can be a demo user

Acceptance Criteria

- Given that I am a demo user, after I click the demo user button, all functionality on the site will be avaible to test
- Given that I am a demo user and I try to submit a review, it will not be saved to the database
- Given that I am a demo user, cookbooks I create will not be saved

# Logout

As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.

Questions

- Given that I am a logged in user, will I be asked that I want to logout when I click the logout button?
  - The user will be asked if they want to logout when clicking the logout button to ensure that they did not hit the button by accident.
- When I log out, will my information still be visible to other users on the same device?
  - The information that belongs to the user will not be visible to anyone when the user logs out.
- Where is the logout button located?
  - The logout button lives on the navigation bar across all pages

Acceptance Criteria

- As a logged in user, I can click the logout button, which will ask if I want to logout.
- When a logged in user is sure they want to logout and clicks the logout button a second time, they will be logged out from the site, hiding all of their information, and must log back in to their account to continue using the site.

# Venue

As a loggin-in user or a logged out user, I want to navigate the site to view the different locations the site offers

Questions

- Who can view the venues on the site?
    - Anyone one can view all of the locations that the site has to offer
- What information is displayed about the venue?
    - The venue will have a list of amenities that it has to offer, as well as an average price, and its location
- How will a user know the availability of the venue?
    - The venue page will have a calendar displayed with available dates

Acceptance Criteria
- Any type of user can view all of the information about the venue

# Write a review

As a logged-in user, I want to write reviews and see other reviews users have written.

Questions

- When can a user write a review?
  - A user can write a review any time, but users who have booked the venue they are writing a review for will be marked with a verified booking. This is to seperate those who have used the venue from people who have maybe been a guest at the venue, or any other reason someone wants to leave a review
- Will the user be prompted to leave a review?
    - The user will recieve an email prompting them to leave a review on whatever venue they had booked

Acceptance Criteria

- After the date of the user's booking has passed, they will have the option to leave a review, and will recieve an email to leave a review
- After filling out the review, all other users will be able to see that review instantly.

# Edit a review

As a logged-in user, I want to be able to edit my own reviews that I have written.

Questions

- Can I edit a review?
  - The user will only have access to edit reviews they have written.

Acceptance Criteria

- A user can edit their own reviews and edit the rating they gave to that recipe.

# Delete a review

As a logged-in user, I want to be able to delete my own reviews, so that I can retract my thoughts from the rest of the users so none of the users in GoodEats can see it anymore, including myself.

Questions

- Can I delete a review?
  - The user will only have access to delete reviews they have written.

Acceptance Criteria

- A user can delete their own reviews.
