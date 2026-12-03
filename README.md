# QuickNotes – Note Taking Application

## About the Project
QuickNotes is a simple web-based note-taking application developed using Python Flask, SQLite, HTML, CSS, and JavaScript.

It allows users to create, view, edit, and delete notes through a clean and user-friendly interface.

## Features
- Add new notes
- View saved notes
- Edit existing notes
- Delete notes
- Store notes in an SQLite database
- Simple and responsive user interface

## Technologies Used
- Python
- Flask
- SQLite
- HTML
- CSS
- JavaScript

## Project Structure
```text
Quicknotes/
│
├── app.py
├── notes.db
├── requirements.txt
│
├── static/
│   └── style.css
│
└── templates/
    └── index.html
```

## How to Run the Project

1. Install Python.
2. Open the project folder in VS Code.
3. Install dependencies:

```bash
py -m pip install -r requirements.txt
```

4. Run the application:

```bash
py app.py
```

5. Open your browser and visit:

```text
http://127.0.0.1:5000
```

## Database
SQLite is used to store notes locally in the `notes.db` database.

## Developed As
Internship Project – QuickNotes