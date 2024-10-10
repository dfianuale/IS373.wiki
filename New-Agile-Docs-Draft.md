# Initiative
As a user, I want to register and log in to a hypothetical website.

## Epic 1: Registration
### Story 1:
As a user, I want to choose a username to register with and enter it in the "Username" field.
- Valid usernames should not contain spaces.
- Users should be warned if the username they chose is already in use or is invalid.
- Upon submission of the form, the user's username should be stored.

### Story 2:
As a user, I want to choose and enter my password in the "Password" field.
- Valid passwords should be at least 8 characters in length, and contain at least one capital letter, at least one number, and at least one symbol.
- Valid passwords should not contain spaces.
- The password field should contain an indication of how strong a user's password is.
- Users should be warned if they try to register with an invalid password.
- Upon submission of the form, the password should be hashed and stored.

### Story 3:
As a user, I want to enter my password in the "Confirm Password" field to confirm it.
- The "Confirm Password" field should check to see if the password entered in it completely matches what is entered in the "Password" field.
- Users should be warned if the passwords do not match.

## Epic 2: Login
### Story 4:
As a user, I want to enter my username to log in.
- Users should be warned if the password they entered is invalid (e.g. contains spaces).

### Story 5:
As a user, I want to enter my password to log in to the site.
- Users should be told if their password was entered incorrectly.
- The login page should have a link at the bottom to reset one's password.