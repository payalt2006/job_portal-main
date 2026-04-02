# Local Setup - Job Portal

## Prerequisites

- XAMPP / WAMP / LAMP with PHP 7.4+ and MySQL
- Web browser

## Installation

```
# copy the project folder into your web root (e.g. C:\xampp\htdocs\job_portal)
# start Apache and MySQL from the XAMPP control panel
# create a database named job_portal and import the schema from docs/DATABASE.md
```

## Run

```
# open http://localhost/job_portal/ in your browser
# default connection in db.php: localhost / root / empty password / job_portal
```

## Verify the setup

- Start Apache and MySQL, then sign in through `admin_login.php`.
- Create a company and a customer, edit both, then delete them.
- Confirm logout redirects back to the login screen.
