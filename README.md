# Secure Login System

A beginner-friendly secure login web application built with Python, Flask, SQLite, HTML and CSS.

## Features

- User registration and login
- Password hashing using Werkzeug (passwords are not stored as plain text)
- Username and password input validation
- Parameterized SQL queries to help prevent SQL injection
- Session-based authentication
- Protected dashboard page
- Logout functionality
- CSRF protection for forms
- Basic security response headers
- Session cookie settings: HttpOnly and SameSite

## Technology stack

- Python
- Flask
- SQLite
- HTML
- CSS

## Requirements

- Python 3.10 or newer
- pip

## Run locally

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

4. Activate it:

   **Windows PowerShell**
   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   **Windows Command Prompt**
   ```cmd
   .venv\Scripts\activate
   ```

   **macOS / Linux**
   ```bash
   source .venv/bin/activate
   ```

5. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

6. Set a strong secret key before running the app.

   **Windows PowerShell**
   ```powershell
   $env:SECRET_KEY = "replace-this-with-a-long-random-secret"
   ```

   **macOS / Linux**
   ```bash
   export SECRET_KEY="replace-this-with-a-long-random-secret"
   ```

7. Start the application:

   ```bash
   python app.py
   ```

8. Open `http://127.0.0.1:5000` in your browser.
9. Register an account, log in, open the dashboard and test logout.

The SQLite database (`users.db`) is created automatically the first time the application starts. It is excluded from GitHub by `.gitignore`.

## Security notes

- Passwords are hashed with Werkzeug's password-hashing utilities.
- SQL statements use placeholders (`?`) rather than joining user input into SQL strings.
- Flask-WTF adds CSRF tokens to forms.
- The dashboard requires an authenticated session.
- Logout clears the session.
- For deployment, use HTTPS, a strong secret key stored outside source code, production hosting settings, and a production WSGI server. Do not use Flask's development server for a public deployment.

## Current limitations

- Two-factor authentication (2FA) is not included in this version; it was listed as an optional feature in the task.
- This is an educational demonstration, not a complete production identity system.
- Add rate limiting, password reset, email verification and security monitoring before real-world deployment.

## Project structure

```text
secure-login-system/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── templates/
│   ├── base.html
│   ├── register.html
│   ├── login.html
│   └── dashboard.html
└── static/
    └── style.css
```

## Testing checklist

- [ ] Register a new account.
- [ ] Try registering the same username again.
- [ ] Try a password shorter than 8 characters.
- [ ] Log in with the correct password.
- [ ] Try logging in with an incorrect password.
- [ ] Open `/dashboard` without logging in; it should redirect to the login page.
- [ ] Log out and confirm the dashboard is protected.

## Author

Add your name and college details here if required.
