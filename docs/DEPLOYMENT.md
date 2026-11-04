# Deployment Guide - Job Portal

## Steps

- Upload the folder to shared PHP hosting or run it under XAMPP/Apache.
- Create the `job_portal` database, import the schema, and update credentials in `db.php`.
- Keep `localhost` URLs in mind when moving to a subdirectory on the server.

## Pre-deployment checklist

- [ ] Configuration values are set for the target environment.
- [ ] Build or syntax checks pass locally.
- [ ] Sensitive keys are not committed to the repository.
- [ ] README and docs reflect the deployed version.
