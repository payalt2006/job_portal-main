# Architecture - Job Portal

## Overview

Job Portal is a classic PHP/MySQL admin application built while learning full-stack web development. It provides an admin login with sessions, a Bootstrap dashboard, CRUD screens for companies and customers, and the beginnings of a job creation module.

## Tech stack

- PHP
- MySQL (mysqli)
- HTML5
- CSS3
- Bootstrap
- Vanilla JavaScript

## How it fits together

- Classic server-rendered PHP: each page connects to MySQL through `db.php` (or legacy `include/connection/db.php` paths) and renders HTML directly.
- Sessions protect dashboard pages - `header.php` redirects unauthenticated visitors to `admin_login.php`.
- Bootstrap provides the dashboard shell, tables and forms.
- Admin and customer records share `admin_login`, separated by `admin_type`.

## Project layout

```
db.php                       -> mysqli connection to the job_portal database
admin_login.php              -> admin login form and credential check
header.php / sidebar.php     -> shared dashboard layout partials
admin_dashboard.php          -> dashboard landing page
create_company.php / add_company.php / Company_add.php -> company creation screens
company_edit.php / company_delete.php -> company update and delete
customers.php / add_customer.php / customer_add.php / customer_edit.php / customer_delete.php -> customer management
job_create.php               -> job creation module scaffold
admin_dashboard.css / admin_login.css / admin_login.js -> styles and scripts
```

## Design notes

- Familiar Bootstrap admin layout with sidebar and breadcrumb navigation.
- Table-based lists for companies and customers keep CRUD actions one click away.
- Separate login page styling gives the entry point a distinct look.
