# Poll Application

A simple Poll Application built with **Django** (backend) where users can view questions, vote on choices, and see results. This project is created for learning Django, REST APIs, and backend development.

---

## 🚀 Features

- Create Poll Questions
- Add multiple choices per question
- Vote on choices
- View poll results
- Django Admin support
- Clean project structure

---

## 🛠 Tech Stack

- **Backend:** Django / Django REST Framework (optional)
- **Database:** SQLite (default)
- **Language:** Python 3.x

---

## 📂 Project Structure

project/


│── backend/
│ ├── poll/ # Main app
│ ├── backend/ # Django project root
│ └── manage.py
└── README.md


---

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/poll-project.git
cd poll-project
python -m venv venv
source venv/bin/activate       # macOS/Linux
venv\Scripts\activate          # Windows
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
✅ Usage

Open the site and view available poll questions

Click a question to vote

Submit your vote

View results instantly


