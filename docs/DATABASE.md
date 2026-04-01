# Database Schema Reference

The application connects through `db.php` to a MySQL database named `job_portal`. The schema below is derived from the SQL queries used across the PHP files.

## Database

```sql
CREATE DATABASE IF NOT EXISTS job_portal;
USE job_portal;
```

## `admin_login`

Stores both administrator accounts and customer/user records (distinguished by `admin_type`).

```sql
CREATE TABLE admin_login (
  id INT AUTO_INCREMENT PRIMARY KEY,
  admin_email VARCHAR(255) NOT NULL UNIQUE,
  admin_pass VARCHAR(255) NOT NULL,
  admin_username VARCHAR(255),
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  admin_type INT DEFAULT 0
);
```

## `company`

Stores companies created from the company management screens.

```sql
CREATE TABLE company (
  id INT AUTO_INCREMENT PRIMARY KEY,
  company VARCHAR(255) NOT NULL,
  des TEXT
);
```

## Notes

- `db.php` currently connects with `mysqli_connect("localhost", "root", "", "job_portal")`. Update the credentials there for your environment.
- Passwords are stored as plain text in this learning project; hashing with `password_hash()` is listed on the roadmap.
