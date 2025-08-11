# 🐞 Bug Tracker WebApp

A role-based Bug Tracker built with **Flask**, featuring:
- Object-Oriented Models (User, Bug)
- Authentication (Register/Login/Logout)
- Admin/User dashboards
- Bug tracking with status, severity, progress, and comments
- REST API for bugs
- Assign/unassign bugs (admin)
- Responsive Bootstrap UI with filters
- Ready for Vercel deployment

---

## 🚀 Features

### 👤 Roles
- **Admin**: Manage all bugs, assign users, view full system.
- **User**: See only assigned bugs, update progress, comment.

### 🐞 Bug Fields
- Title, Description
- Severity: Low / Medium / High
- Status: Open / In Progress / Done
- Progress: 0-100%
- Comments
- Assigned To: user (nullable)

### 🔐 Auth
- Register, Login, Logout with Flask-Login
- Passwords hashed using Werkzeug

---

## 🧱 Tech Stack

- Flask + Flask-SQLAlchemy
- Flask-Login
- Bootstrap 5
- SQLite
- Jinja2
- JavaScript (filtering)
- Vercel-compatible

---

## 🗂️ Directory Structure

```
bug_tracker/
├── app.py
├── config.py
├── setup_db.py
├── models/
│   ├── __init__.py
│   ├── user.py
│   └── bug.py
├── routes/
│   ├── auth.py
│   └── bug_api.py
├── templates/
│   ├── base.html
│   ├── register.html
│   ├── login.html
│   └── dashboard.html
├── static/
│   ├── style.css
│   └── script.js
├── tests/
│   ├── test_auth.py
│   └── test_bug_api.py
├── requirements.txt
├── vercel.json
└── README.md
```

---

## 🧪 Tests

Run tests with `pytest`:

```bash
pytest tests/
```

---

## 🧑 Authors & License

MIT License © 2025