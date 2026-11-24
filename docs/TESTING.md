# Testing Guide - Job Portal

## Manual verification

- Start Apache and MySQL, then sign in through `admin_login.php`.
- Create a company and a customer, edit both, then delete them.
- Confirm logout redirects back to the login screen.

## Before opening a pull request

1. Run the checks above on your machine.
2. Re-run any affected flow after your final change.
3. Mention what you tested in the pull request description.

## Future improvements

Automated tests are tracked on the roadmap. Contributions adding unit or end-to-end tests are welcome.
