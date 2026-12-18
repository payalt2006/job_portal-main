# Job Portal

> PHP + MySQL admin panel for managing companies, customers and job listings

## Overview

Job Portal is a classic PHP/MySQL admin application built while learning full-stack web development. It provides an admin login with sessions, a Bootstrap dashboard, CRUD screens for companies and customers, and the beginnings of a job creation module.

## Features

- Admin login with PHP session authentication
- Bootstrap 5 dashboard layout with sidebar navigation
- Company management (create, list, edit, delete)
- Customer / user management (create, list, edit, delete)
- Job creation screen scaffold
- Separate admin login styling and scripts

## Tech Stack

- PHP
- MySQL (mysqli)
- HTML5
- CSS3
- Bootstrap
- Vanilla JavaScript

## Project Structure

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

## Getting Started

### Prerequisites

- XAMPP / WAMP / LAMP with PHP 7.4+ and MySQL
- Web browser

### Installation

```
# copy the project folder into your web root (e.g. C:\xampp\htdocs\job_portal)
# start Apache and MySQL from the XAMPP control panel
# create a database named job_portal and import the schema from docs/DATABASE.md
```

### Run

```
# open http://localhost/job_portal/ in your browser
# default connection in db.php: localhost / root / empty password / job_portal
```

## Usage

- Open the app in your browser and sign in through `admin_login.php`.
- Use the sidebar to open the dashboard.
- Create, edit and delete companies from the Company screens.
- Create, edit and delete customer users from the Customers screens.
- Use `logout.php` to end the admin session.

## Roadmap

- Replace plain-text passwords with `password_hash()` / `password_verify()`
- Use prepared statements to prevent SQL injection
- Consolidate duplicate include paths and form handler files
- Complete the job creation and listing module
- Add search, pagination and validation messages
- Build a public-facing job board page

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Documentation Index

| Document | Description |
| --- | --- |
| [docs/SETUP.md](docs/SETUP.md) | Local setup and installation |
| [docs/USAGE.md](docs/USAGE.md) | Usage walkthrough and examples |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Architecture and data flow |
| [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | Configuration reference |
| [docs/TESTING.md](docs/TESTING.md) | Testing guide |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Deployment guide |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Common issues and fixes |
| [docs/FAQ.md](docs/FAQ.md) | Frequently asked questions |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Project roadmap |
| [CHANGELOG.md](CHANGELOG.md) | Changelog |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contributing guidelines |
