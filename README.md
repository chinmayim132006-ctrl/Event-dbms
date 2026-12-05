EventHub – Event Management & QR-Based Attendance System

A web-based event management and attendance tracking application built using Flask and SQLite. EventHub simplifies event organization, student registrations and attendance verification through QR code scanning.

Overview

Managing college events often involves multiple manual processes, including event registration, participant management and attendance tracking.

EventHub aims to simplify these processes through a centralized web application that allows users to manage events, organize participants and record attendance using QR code scanning.

The application combines backend development, database management, user authentication and QR-based attendance functionality.

Features

1. User Authentication

- User login and session management.
- Authentication using Flask-Login.
- Secure password handling.

2. Event Management

- Create and manage college events.
- Organize events by department.
- Maintain event-related information.
- Manage event participation.

3. QR-Based Attendance System

- QR code-based attendance scanning.
- Record attendance in the database.
- Verify attendance against event registrations.
- Reduce manual attendance management.

4. Database Management

- SQLite database integration.
- Flask-SQLAlchemy ORM for database operations.
- Structured storage of user, event and attendance information.

Technology Stack

Category| Technologies
Backend| Python, Flask
Database| SQLite
ORM| Flask-SQLAlchemy
Authentication| Flask-Login
Frontend| HTML, CSS, JavaScript
Attendance| QR Code Scanning
Development Tools| VS Code, Git, GitHub

Application Workflow

1. Users access the application and authenticate.
2. Events are created and organized.
3. Participants register for available events.
4. QR codes are used during attendance verification.
5. Scanned attendance information is processed and stored in the database.
6. Attendance records can be used for event tracking.

Project Structure

The following is an example structure. Adjust it to match your actual repository.

EventHub/
│
├── app.py
├── database.db
├── requirements.txt
│
├── templates/
│   ├── index.html
│   ├── login.html
│   ├── dashboard.html
│   └── events.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
└── README.md

Installation and Setup

Prerequisites

- Python 3.9 or later
- pip
- Git

1. Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL

2. Navigate to the Project Directory

cd EventHub

3. Create a Virtual Environment

python -m venv venv

Activate it on Windows:

venv\\Scripts\\activate

4. Install Dependencies

pip install -r requirements.txt

If you don't have a requirements.txt file yet, install the dependencies used by your application and generate it:

pip freeze > requirements.txt

5. Configure the Application

Set the Flask application entry point according to your actual Python filename.

For example, if your main file is app.py:

flask --app app run --debug

Alternatively, use your existing application startup command.

6. Open the Application

Visit:

http://127.0.0.1:5000

Database

EventHub uses SQLite for data persistence and Flask-SQLAlchemy for database operations.

The database stores application information such as users, events, registrations and attendance records, according to the implemented schema.

Learning Outcomes

Through this project, the development process involves:

- Building web applications using Flask.
- Implementing authentication and session management.
- Working with relational databases and ORM operations.
- Integrating QR-based attendance functionality.
- Understanding backend validation and attendance workflows.
- Organizing application code and managing dependencies.

Future Improvements

Potential improvements include:

- Role-based access control for administrators, organizers and students.
- Unique, event-specific QR tokens.
- Stronger duplicate attendance prevention.
- Attendance analytics and visual dashboards.
- Exportable attendance reports.
- Automated event notifications.

Project Status

Developed as an academic software development project.

Author

Chinmayi M

GitHub: https://github.com/chinmayim132006-ctrl

---

EventHub – Simplifying college event management and attendance tracking.
