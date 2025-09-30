#  Birthdays Web App

A simple Flask web application to keep track of friends’ birthdays.  
This project is part of CS50’s Web Track.

---

##  Features
- Add a friend’s birthday (name, month, day).
- Display all birthdays stored in the database.
- Input validation (empty fields, invalid months/days).
- Data stored in a SQLite database (`birthdays.db`).
- Styled with CSS (in `static/styles.css`).

---

## 📂 Project Structure
birthdays/
├── app.py # Flask application
├── birthdays.db # SQLite database
├── static/
│ └── styles.css # Styling
└── templates/
└── index.html # HTML template

yaml
Copy code

---

##  Setup & Usage

1. Clone or download this repository.
2. Make sure you have **Flask** and **cs50** libraries installed:
   ```bash
   pip install flask cs50
Run the Flask app:

bash
Copy code
flask run
Open your browser and go to:

cpp
Copy code
http://127.0.0.1:5000/
 Database
The app uses a SQLite database birthdays.db with a table:

sql
Copy code
CREATE TABLE birthdays (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    month INTEGER NOT NULL,
    day INTEGER NOT NULL
);
 Future Improvements
Add delete functionality (remove a birthday).

Add edit functionality (update an existing birthday).

Add search or sorting options.

 Acknowledgements
This project is based on CS50’s Web Programming with Python and JavaScript.
