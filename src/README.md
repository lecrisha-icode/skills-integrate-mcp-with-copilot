# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Teacher login for signing up and unregistering students
- Public activity and participant lists

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Set up teacher accounts. Copy `teachers.example.json` to `teachers.json` in
   this directory. Generate a password hash for each assigned teacher password:

   ```
   python -c 'import hashlib,secrets; password=input("Teacher password: "); salt=secrets.token_bytes(16); print("pbkdf2_sha256$600000$"+salt.hex()+"$"+hashlib.pbkdf2_hmac("sha256", password.encode(), salt, 600000).hex())'
   ```

   Add each account to `teachers.json` in this format:

   ```json
   {
     "teachers": [
       {
         "username": "teacher-username",
         "password_hash": "pbkdf2_sha256$600000$<salt-hex>$<hash-hex>"
       }
     ]
   }
   ```

   `teachers.json` is local configuration and is ignored by Git. Do not store
   plaintext passwords in it or commit it. Use HTTPS when deploying the
   application; HTTP Basic credentials are sent with each teacher-only request.

3. Run the application from this directory:

   ```
   uvicorn app:app --reload
   ```

4. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint                                                          | Description                                                         |
| ------ | ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| GET    | `/activities`                                                     | Get all activities with their details and current participant count |
| POST   | `/auth/login`                                                     | Validate teacher credentials using HTTP Basic authentication        |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu` | Teacher-only student signup                                         |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Teacher-only student unregister                                     |

Use the Teacher login button in the website to sign in. Students can view
activities and participants without signing in, but only authenticated
teachers can make changes.

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

All data is stored in memory, which means data will be reset when the server restarts.
