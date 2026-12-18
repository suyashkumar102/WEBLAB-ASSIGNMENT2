# Public Grievances Submission Form

A web lab assignment: a Bootstrap-based grievance submission form with client-side validation, a procedural PHP backend (`mysqli`, prepared statements), file-upload handling, and a MySQL database that stores and re-displays each submitted grievance.

## Project structure

| Path | Purpose |
| --- | --- |
| `index.html` | Grievance form (Bootstrap layout, jQuery validation) |
| `style.css` | Custom theme |
| `script.js` | Client-side validation and animations |
| `submit.php` | Server-side validation, upload handling, insert + retrieve |
| `db.php` | MySQL connection (configured via environment variables) |
| `database.sql` | Schema for the `grievances` table |
| `storage/uploads/` | Uploaded attachments (denied direct web access via `.htaccess`) |
| `vendor/` | Bootstrap and jQuery assets |
| `SETUP.md` | Local and hosting setup instructions |

## Running locally

1. Install PHP (with `mysqli`, `fileinfo`, `mbstring`) and MySQL.
2. Create the database and import the schema: `database.sql`.
3. Configure via environment variables: `GRIEVANCE_DB_HOST`, `GRIEVANCE_DB_NAME`, `GRIEVANCE_DB_USER`, `GRIEVANCE_DB_PASSWORD`.
4. Serve the project: `php -S localhost:8000`, then open `index.html` through the server.

See `SETUP.md` for full local and InfinityFree hosting steps.

## FORM SUBMISSION
<img width="678" height="464" alt="Screenshot 2026-12-18 220054" src="https://github.com/user-attachments/assets/66ef1a9c-65f7-41a6-a5ff-49b2402f5f01" />

## Database Screenshot
The `grievances` table after a test submission:

<img width="1907" height="917" alt="Screenshot 2026-12-18 220423" src="https://github.com/user-attachments/assets/a0c44bec-7586-40ad-9247-684db045faa0" />

