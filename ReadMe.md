# StudyMate AI

An AI-powered study assistant that helps students learn faster by allowing them to upload study materials and ask questions in natural language. The application retrieves relevant information from uploaded documents and provides accurate, context-aware answers.

---

## Domain

AI-Powered Applications

---

## Problem Statement

Students who study from multiple PDFs, notes, and online resources struggle to quickly find accurate answers because information is scattered across different documents. StudyMate AI enables students to upload their study materials and receive instant AI-powered answers with references to the relevant content.

---

## Features

* User Authentication (Sign Up & Login)
* Secure Dashboard
* Upload PDF Study Materials
* AI-Powered Question Answering
* Contact & Feedback Form
* Automated Email Confirmation
* Responsive User Interface

---

## Tech Stack

### Frontend

* React.js
* Tailwind CSS
* Axios
* React Router

### Backend

* Django
* Django REST Framework
* JWT Authentication

### Database

* PostgreSQL

### Deployment

* Vercel (Frontend)
* Render (Backend)

---

## Project Structure

```text
studymate-ai/
│
├── frontend/
├── backend/
├── README.md
└── .gitignore
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/your-username/studymate-ai.git
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Backend

```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate

pip install -r requirements.txt

python manage.py migrate
python manage.py runserver
```

---

## Future Scope

* Chat history
* Multiple document support
* Voice-based questions
* Flashcard generation
* Quiz generation
* Dark Mode

---

## Developer

**Name:** Sanya Jain

---

## License

This project is developed for the Kalvium Pair Sprint Hackathon and is intended for educational purposes.
