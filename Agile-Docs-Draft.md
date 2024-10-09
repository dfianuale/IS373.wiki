# Initiative
Title: Set up User Registration and Login systems for a hypothetical website

## Epic 1: User Registration
### Story 1: 
As an end-user, I want to create an account on this website to be able to log in whenever I need to.

Acceptance Criteria:
- The registration page contains fields for a username, email address, first and last name, password, and password confirmation.
- Users will be notified if the username and/or email they wish to use is unavailable.
- The password field should check to see if the desired password has capital and lowercase letters, at least one number, at least one special character, and at least eight characters overall.
- The password confirmation field should check if the password entered in it matches the first password field.

### Story 2:
As a site administrator, I want to view all registered users in one page to keep track of who uses the website.

Acceptance Criteria:
- The Users page should show a complete list of all registered users, and their names if applicable, in an easy-to-read table.
- It should also provide a (hidden by default) column containing their login information, for retrieval of lost passwords.
- Users' login information should be kept as secure as possible, to prevent it from being leaked in the event of a cyber attack.

## Epic 2: Login
### Story 3:
As an end-user, I want to log in to this website to access my account and anything stored in it from the website. 

Acceptance Criteria:
- The Login page should contain an email/username field, a password field, a Submit button, and an option to reset one's password.
- The page should stop users and notify them if they attempt to log in with any incorrect credentials.
- The reset password field should prompt the user for their email, then send them an email containing a temporary password to log in to the site with. 