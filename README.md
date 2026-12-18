# FitTrack — Fitness and Workout Management Application

FitTrack is a Django-based fitness management application designed to help users explore exercise programmes, track fitness activity and interact with structured workout information.

The project combines backend application development, database modelling and an interactive web interface to organise fitness-related information.

It also includes an examiner build workflow that packages the application for local demonstration without requiring the target machine to have Python or MySQL installed.

## Core Functionality

The application includes:

- Exercise catalogue and categorisation.
- Exercise descriptions and supporting media.
- Workout-related information and programme organisation.
- User-facing fitness application views.
- Django administrative management.
- Local demo data and examiner-mode support.

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | Python, Django |
| Database | MySQL for development, SQLite for examiner mode |
| Frontend | HTML, CSS, JavaScript |
| Data management | Django ORM and fixtures |
| Packaging | PyInstaller |
| Development | Git, Python virtual environments |

## Application Architecture

```text
              User Interface
                    |
                    |
               Django Views
                    |
              Django Models
                    |
          ┌─────────┴─────────┐
          |                   |
       MySQL                SQLite
   Development          Examiner Mode
```

## Repository Structure

```text
Fitness_project/
├── Core/
│   ├── Core/
│   ├── exercises/
│   ├── manage.py
│   └── examiner_launcher.py
├── build/
├── dist/
├── EXAMINER_BUILD.md
├── build_examiner.bat
└── build_examiner.spec
```

## Getting Started

### Prerequisites

- Python 3.10+
- pip
- Git
- MySQL for the standard development configuration

### 1. Clone the repository

```bash
git clone https://github.com/Trixiemacharia/Fitness_project.git
cd Fitness_project
```

### 2. Create a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

Install the Python dependencies specified by the project.

### 4. Configure the database

Configure your local database settings in the Django project settings.

### 5. Run migrations

```bash
cd Core
python manage.py migrate
```

### 6. Create an administrator account

```bash
python manage.py createsuperuser
```

### 7. Start the application

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

## Examiner Build

The project includes a dedicated examiner-mode packaging workflow.

The packaged application:

- Uses a local SQLite database.
- Stores application data separately from the development database.
- Applies migrations automatically on launch.
- Seeds demonstration users and sample dashboard data.
- Opens the browser at the login page.
- Can run on a machine without a separate Python or MySQL installation.

### Build the executable

On Windows:

```bash
venv\Scripts\python.exe -m pip install pyinstaller
build_examiner.bat
```

The packaged application is generated in:

```text
dist/FitTrackExaminer
```

For detailed instructions, see [EXAMINER_BUILD.md](EXAMINER_BUILD.md).

## Engineering Concepts

This project demonstrates practical experience with:

- Django application architecture.
- Relational database modelling.
- CRUD workflows.
- Data fixtures and database seeding.
- Development and demonstration environments.
- Application packaging.
- Separating local demo data from development data.

## Project Status

Academic and development project. The examiner build is intended for local demonstration and should not be treated as a production deployment.

## Author

**Stacy Macharia**

GitHub: https://github.com/Trixiemacharia

LinkedIn: https://linkedin.com/in/stacy-macharia-3bb908412
