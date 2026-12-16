<div align="center">

<img src="assets/banner.png" alt="FUNAAB Final-Year Project Management System" width="100%"/>

<br/>

### A web-based platform for managing final-year projects at the Federal University of Agriculture, Abeokuta (FUNAAB), from topic selection to final approval.

<br/>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.0-000000?style=for-the-badge&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Storage-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Jinja2](https://img.shields.io/badge/Jinja2-Templates-B41717?style=for-the-badge&logo=jinja&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-2ea44f?style=for-the-badge)

[Features](#-key-features) •
[Screenshots](#-screenshots) •
[Workflow](#-how-it-works) •
[Tech Stack](#-technology-stack) •
[Getting Started](#-getting-started) •
[Security](#-security) •
[Database](#-database-design)

</div>

---

## 📖 About

The **FUNAAB Final-Year Project Management System** brings the whole final-year project process into one place. Administrators set up sessions, topics and supervisors. Students pick or propose topics, track milestones and submit documents. Lecturers review proposals and documents and give feedback, all with live progress and in-app notifications.

It is built with **Python, Flask, Jinja2, custom HTML5/CSS3** and a small amount of vanilla JavaScript. **Production runs on Supabase PostgreSQL and a private Supabase Storage bucket** for submitted documents. No frontend framework, Bootstrap or Node.js is required.

---

## 👥 User Roles

There are three roles, and **accounts are created by the administrator only**. There is no public registration.

| Role | What they do |
|---|---|
| 🛡️ **Administrator** | Manages users, academic sessions, topics, supervisor assignments, deadlines and project monitoring. |
| 👨‍🏫 **Lecturer** | Reviews topic proposals and submitted documents of assigned students, and sends feedback. |
| 🎓 **Student** | Chooses or proposes a topic, tracks milestones, submits documents and reads feedback. |

---

## ✨ Key Features

### 🛡️ Administrator
- **Account management:** create students and lecturers, search, filter, edit, activate and deactivate.
- **Academic sessions:** create, edit, activate, close and reopen. Only one session can be current.
- **Project topics:** create drafts, publish, edit, archive and restore, and view student proposals.
- **Supervisor assignments:** assign and change supervisors (history is kept), with workload per lecturer.
- **Deadlines:** set milestones for one project or for every open project in a session.
- **Project monitoring:** filter by session, student, lecturer, status, topic approval and submission status.
- **Dashboard:** live totals for students, lecturers, projects, pending approvals and pending submissions.

### 🎓 Student
- **Available topics:** browse published topics with search and availability status.
- **Propose a topic:** send your own idea to your supervisor, edit after a revision request, or withdraw it.
- **My project:** topic, supervisor, milestones, deadlines, submission history and feedback.
- **Document submissions:** upload the Project Proposal, Chapters One to Five and the Final Project Document.
- **Versioning:** every upload is a new version, so earlier versions are never overwritten.
- **Notifications:** supervisor assignment, topic decisions, feedback and deadlines due within 7 days.

### 👨‍🏫 Lecturer
- **Topic reviews:** approve, reject or request a revision on student proposals.
- **Document reviews:** download, comment on, approve, reject or request revisions on submissions.
- **My students and projects:** progress, topic approval, milestones and waiting documents.
- **Feedback:** send general feedback and see everything you have sent.
- **Notifications:** new students, proposals and submitted documents.

### 🔐 For everyone
- Email and password login with **hashed passwords**
- **Forced password change** on first login or after an admin reset
- Role-based dashboards with a shared green-and-white interface and mobile menu
- Every figure comes from the database, with clear empty states when there are no records

---

## 📸 Screenshots

### 🔑 Login
<div align="center">
  <img src="assets/login.png" alt="Login page" width="90%"/>
</div>

### 🛡️ Administrator Dashboard
<div align="center">
  <img src="assets/admin-dashboard.png" alt="Administrator dashboard" width="90%"/>
</div>

### 📁 Student: My Project
<div align="center">
  <img src="assets/student-project.png" alt="Student project page" width="90%"/>
</div>

### 📤 Student: Document Submissions
<div align="center">
  <img src="assets/student-submissions.png" alt="Student submissions page" width="90%"/>
</div>

### ✅ Lecturer: Document Review
<div align="center">
  <img src="assets/lecturer-review.png" alt="Lecturer document review" width="90%"/>
</div>

> 💡 *These are illustrative previews with sample data. Replace them with real screenshots of your app by saving them in `assets/` with the same file names.*

---

## ⚙️ How It Works

```mermaid
flowchart LR
    A[🛡️ Admin creates accounts,<br/>session and topics] --> B[🎓 Student picks or<br/>proposes a topic]
    B --> C[👨‍🏫 Lecturer reviews<br/>the topic]
    C -->|Approved| D[📅 Milestones and<br/>deadlines]
    C -->|Revision requested| B
    D --> E[📤 Student uploads<br/>a document]
    E --> F[👨‍🏫 Lecturer reviews<br/>the version]
    F -->|Approved| G[✅ Progress updated]
    F -->|Revision requested or rejected| E
```

**Document statuses:** `Submitted` → `Under Review` (when the supervisor opens it) → `Approved`, `Rejected` or `Revision Requested`. A decision applies to **one version only** and is final. Approving v1 never approves v2.

**Topic statuses:** `Pending Review`, `Approved`, `Rejected`, `Revision Requested` and `Withdrawn`.

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| **Backend** | Python 3.10+, Flask 3.0 |
| **Database (production)** | Supabase PostgreSQL |
| **File storage (production)** | Supabase Storage (private bucket) |
| **Templating** | Jinja2 |
| **Frontend** | Custom HTML5, CSS3 and vanilla JavaScript |
| **Authentication** | Flask sessions with Werkzeug password hashing |
| **Testing** | `unittest` (local SQLite and filesystem uploads are used by tests only) |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10 or newer
- A Supabase project (PostgreSQL database and a private Storage bucket)

### 1. Clone and install

```powershell
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Configure the environment

Set a strong session secret:

```powershell
$env:SECRET_KEY = "a-long-random-value"
```

Then set your Supabase database and storage settings. The exact variable names, the one-time data and file migration, and the deployment checks are in **[SUPABASE_MIGRATION.md](SUPABASE_MIGRATION.md)**.

> 🔒 Never commit secrets or connection strings. Keep them in environment variables.

### 3. Prepare the database

```powershell
# Create missing tables and apply safe schema updates
flask --app app init-db
```

### 4. Create the first administrator

No password is hardcoded. You will be prompted for the name, email and a hidden-input password:

```powershell
flask --app app create-admin
```

Or pass the non-secret values as options:

```powershell
flask --app app create-admin --name "Project Administrator" --email "admin@funaab.edu.ng"
```

### 5. Run the app

```powershell
python app.py
# or
flask --app app run --debug
```

Open <http://127.0.0.1:5000> and sign in with the administrator account.

### Useful commands

```powershell
# Reset any user's password (hidden input)
flask --app app reset-password --email "user@funaab.edu.ng"

# Run the automated tests
python -m unittest discover -s tests -t . -v
```

---

## 🔐 Security

- **Password hashing** with Werkzeug. Plain-text passwords are never stored or shown.
- **No hardcoded credentials.** The first administrator is created through hidden-input CLI prompts.
- **CSRF protection** on every POST form.
- **Sessions** are HttpOnly and SameSite=Lax, with the secret key kept outside version control.
- **Server-side role checks** on every route, not just in the navigation.
- **Temporary passwords** must be changed before any dashboard page can be opened.
- **Deactivated accounts** are blocked at login and lose any active session.
- **Ownership checks:** students and lecturers only ever see their own data (anything else returns 404).
- **Safe uploads:**
  - PDF and DOCX only, with a 10 MB limit
  - File content must match its extension, and executable names such as `report.exe.pdf` are refused
  - Files are stored in a **private** bucket under random, server-generated names
  - Downloads are permission-checked, sent as attachments and use `nosniff`

For production, run behind **HTTPS**, use a strong `SECRET_KEY` and a production WSGI server.

---

## 🗄️ Database Design

```mermaid
erDiagram
    USERS ||--o{ PROJECTS : "student owns"
    ACADEMIC_SESSIONS ||--o{ PROJECT_TOPICS : contains
    PROJECT_TOPICS ||--o| PROJECTS : "chosen by"
    PROJECTS ||--o{ LECTURER_ASSIGNMENTS : "supervised via"
    USERS ||--o{ LECTURER_ASSIGNMENTS : "lecturer"
    PROJECTS ||--o{ MILESTONES : has
    PROJECTS ||--o{ SUBMISSIONS : receives
    SUBMISSIONS ||--o{ FEEDBACK : "gets"
    USERS ||--o{ NOTIFICATIONS : receives
```

| Table | Purpose |
|---|---|
| `users` | Administrators, lecturers and students |
| `academic_sessions` | Academic years and the current session |
| `project_topics` | Published topics and student proposals |
| `projects` | One final-year project per student |
| `lecturer_assignments` | Supervisor assignment history |
| `milestones` | Project milestones and due dates |
| `submissions` | Document submission history (revisions add rows) |
| `feedback` | Lecturer feedback to students |
| `notifications` | In-app notifications |

> The diagram shows the main relationships. See `schema.sql` for the full definition, constraints and indexes.

---

## 📂 Project Structure

```text
project-management-system/
├── app.py                  # Application factory, security hooks, error pages
├── database.py             # Database connection handling and initialisation
├── models.py               # Database queries used by the routes
├── auth.py                 # Login, logout, password changes, role decorators
├── admin.py                # Administrator routes
├── lecturer.py             # Lecturer routes
├── student.py              # Student routes
├── navigation.py           # Per-role sidebar links
├── schema.sql              # Tables, constraints and indexes
├── requirements.txt
├── SUPABASE_MIGRATION.md   # Supabase setup and migration guide
├── templates/
│   ├── layouts/app.html    # Shared signed-in layout
│   ├── admin/
│   ├── lecturer/
│   └── student/
├── static/
│   ├── css/style.css
│   ├── js/script.js
│   └── images/
├── tests/                  # Automated test suite
└── assets/                 # README images
```

---

## 🧪 Testing

The automated tests use temporary local databases and cover authentication, CSRF, role protection, account management, sessions, topics, assignments, deadlines, student workflows, uploads, versioning and lecturer reviews.

```powershell
python -m unittest discover -s tests -t . -v
```

---

## 🗺️ Development Stages

| Stage | Focus | Status |
|---|---|---|
| 1 | Foundation: schema, landing page, styling | ✅ |
| 2 | Authentication and user management | ✅ |
| 3 | Role dashboards and shared interface | ✅ |
| 4 | Administrator management module | ✅ |
| 5 | Student project management | ✅ |
| 6 | Document submissions and lecturer review | ✅ |
| 7 | Lecturer area (topic reviews, projects, students, feedback) | ✅ |
| 8 | Supabase PostgreSQL and Storage deployment | ✅ |

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m "Add AmazingFeature"`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<div align="center">

### ⭐ If you find this project useful, please give it a star!

Built for the Federal University of Agriculture, Abeokuta 🌱

</div>
