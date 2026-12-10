# LostFind — Lost and Found Web App

LostFind is a Flask-based lost-and-found web application prototype. It provides a web interface for posting and browsing lost or found items, with item descriptions, status information, uploaded images/files, and user accounts.

> **Status:** prototype. Verify the current routes and access controls before using it for real public reports.

## Features visible in the current code

- Python Flask web application.
- SQLite storage for user accounts and item records.
- Session-based route protection.
- Password hashing helpers from Werkzeug.
- Item title, description, status, and file metadata.
- Responsive interface with light/dark theme styling.

This description reflects the inspected application structure; it does not claim that deployment, moderation, notifications, or production-grade security are implemented.

## Tech stack

- Python and Flask
- SQLite
- Werkzeug security utilities
- HTML and CSS

## Run locally

1. Install Python 3.10 or newer.
2. Clone this repository and open its directory.
3. Create a virtual environment and install dependencies:

   ```bash
   python -m venv .venv
   # Linux/macOS
   source .venv/bin/activate
   # Windows PowerShell: .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

4. Generate a unique secret key and configure it before starting the application:

   ```bash
   # Linux/macOS
   export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
   python web.py
   ```

   On Windows PowerShell, set `$env:SECRET_KEY` to a strong random value before running `python web.py`.

Use the local URL shown by the development server. Review the `python/` directory and deployment files if the entry point differs in your checkout.

## Release and privacy gate

**Do not publish a release or deploy this repository with its current tracked data until it has been reviewed.** Multiple SQLite database files and files under `uploads/` are committed to the repository. Their contents have not yet been verified as synthetic/demo-only. Inspect database rows and uploaded images for names, contact details, precise locations, faces, or other personal information before deciding what can remain public.

The `.gitignore` rules prevent future untracked local data from being added, but they do not remove files already tracked by Git or erase them from history. If any committed file contains private data, remove it from the repository in a reviewed change and assess whether Git history cleanup is required. Keep any needed local data backed up outside the repository first.

## Security and privacy checklist

- **The current source contains a hard-coded Flask secret. Replace it with an environment-provided random secret before any deployment.**
- Lost-and-found reports may expose names, locations, contact details, or belongings. Collect the minimum necessary information and provide a clear removal process.
- Add upload limits, content validation, CSRF protection, rate limiting, moderation, and a production WSGI server before public use.
- Never publish passwords, session cookies, or private contact details in issues.

## Bug reports

Open an issue with reproducible steps, expected behaviour, actual behaviour, and non-sensitive logs or screenshots.

## License

Check the repository's license files before redistributing or deploying this project.
