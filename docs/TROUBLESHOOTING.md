# Troubleshooting - Job Portal

If something is not working, work through the table below first. When opening an issue, include the error message and the steps you followed.

| Problem | Things to check |
| --- | --- |
| Connection error on every page | Start MySQL, create the `job_portal` database and import the schema from docs/DATABASE.md. |
| Redirected back to login repeatedly | Make sure cookies/sessions are enabled for localhost and that `session_start()` runs before output. |
| `include(...): failed to open stream` | Adjust the include path for your folder layout; the repository stores partials in the project root. |

## General checklist

1. Confirm every prerequisite in [SETUP.md](SETUP.md) is installed.
2. Re-read the configuration in `.env.example` and ensure required values are set.
3. Check the terminal or browser console for the first error message - later errors are often consequences.
4. Search existing issues before opening a new one.
