# Flask Login App

A simple login system built with Python and Flask as part of my field training internship at **Maan Academy**.

**Student:** Jamil Bassam Jamil Hittini  
**University:** Irbid National University  
**Supervisor:** Dr. Saif Akour  

---

## Features

- Login page with username and password
- Password is hidden while typing (secure input)
- Session management — stays logged in until you logout
- Simple dashboard after login
- Clean UI with HTML & CSS

## How to Run

1. Install dependencies:
```
pip install -r requirements.txt
```

2. Run the app:
```
python app.py
```

3. Open your browser and go to:
```
http://localhost:5000
```

## Login Credentials

| Username | Password   |
|----------|------------|
| jamil    | password123|
| admin    | admin123   |

## Project Structure

```
flask-login-app/
├── app.py              # Main Flask application
├── requirements.txt    # Dependencies
├── static/
│   └── style.css       # Page styling
└── templates/
    ├── login.html      # Login page
    └── dashboard.html  # Dashboard after login
```

## Built With

- Python 3
- Flask
- HTML & CSS
