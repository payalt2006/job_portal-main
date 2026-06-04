# Frequently Asked Questions - Job Portal

### Why do some pages include `include/header.php`?

The project started with an `include/` folder in the original environment; when deploying, either create that folder structure or adjust include paths to the root files.

### What is the default database configuration?

`db.php` uses localhost, user `root`, empty password and database `job_portal`, which matches a default XAMPP setup.

### How do I add an admin account?

Insert a row into `admin_login` with `admin_type = 1` and your chosen email and password.
