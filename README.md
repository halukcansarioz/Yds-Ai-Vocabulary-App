# 🎓 YDS AI Vocabulary App

A modern vocabulary learning application developed for YDS and YÖKDİL exam preparation.

![YDS AI Vocabulary App Preview](Yds-Ai-Vocabulary-App.png)

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688)
![React](https://img.shields.io/badge/React-Frontend-61DAFB)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57)
![Status](https://img.shields.io/badge/Status-Active-success) 
[![CI](https://github.com/halukcansarioz/Yds-Ai-Vocabulary-App/actions/workflows/ci.yml/badge.svg)](https://github.com/halukcansarioz/Yds-Ai-Vocabulary-App/actions/workflows/ci.yml)


## 🎯 Target Audience

This project is designed for:

- YDS students
- YÖKDİL students
- Academic English learners
- Vocabulary-focused language learners

## ✨ Features

- 📚 Vocabulary Management
  - Add words
  - Edit words
  - Delete words
  - Instant search (add, search, edit, and delete words)

- 🎴 Flashcard Study Mode
  - Randomized flashcards
  - Instant review system
  - Progress tracking

- 🧠 Spaced Repetition System (SRS)
  - Daily reviews
  - Weak word detection & analysis
  - Knowledge level tracking

- 📊 Analytics Dashboard
  - Total vocabulary count
  - Known / Medium / Weak statistics
  - Success rate
  - Total review count
  - Most reviewed words

- 📥 CSV Import
  - Bulk vocabulary loading
  - Easy dataset expansion

## Architecture

```mermaid
flowchart LR
    A[React + Vite Frontend] -->|REST API / Axios| B[FastAPI Backend]
    B -->|Prompt / Request| C[AI Service]
    C -->|Generated Content| B
    B -->|SQLAlchemy ORM| D[(SQLite Database)]
    D -->|Query Results| B
    B -->|JSON Response| A
```


## 🛠️ Technologies

### Frontend
- React
- Axios
- CSS

### Backend
- FastAPI
- SQLAlchemy
- SQLite

### Version Control
- Git
- GitHub

## 📋 Roadmap

### Completed
- [x] Flashcard Mode
- [x] Random Study Mode
- [x] Weak Word Tracking
- [x] Progress Dashboard
- [x] CSV Import

### In Progress
- [ ] PDF Vocabulary Extraction
- [ ] AI Word Generator
- [ ] Academic Text Analysis

### Future
- [ ] User Accounts
- [ ] Cloud Sync
- [ ] Mobile Application
- [ ] Automatic meaning generation
- [ ] Academic article analysis
- [ ] Personalized recommendations

## 📁 Project Structure

```text
Yds-Ai-Vocabulary-App/
├── .github/workflows/          # GitHub Actions CI workflows
├── backend/                    # FastAPI backend & SQLAlchemy models
├── frontend/                   # React + Vite frontend
├── .gitignore                  # Git ignore rules
├── CHANGELOG.md                # Project changelog
├── LICENSE                     # MIT License
├── README.md                   # Project documentation
└── Yds-Ai-Vocabulary-App.png   # Project preview image
```

## 🚀 Installation

> **Note on Environment Variables:** The `.env` file is not tracked in this repository. Please create a local `.env` file with the required environment variables before running the application.

### Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## 🌐 Local URLs

Frontend:

```text
http://localhost:5173
```

Backend:

```text
http://127.0.0.1:8000
```

Swagger:

```text
http://127.0.0.1:8000/docs
```

## Author & Contact
- **Haluk Can Sarıöz** — System & Test Engineer @ TÜBİTAK BİLGEM
- **Portfolio:** `https://halukcansarioz.github.io/`
- **LinkedIn:** `https://www.linkedin.com/in/halukcan-sar%C4%B1%C3%B6z/`
- **GitHub:** `https://github.com/halukcansarioz`
- **X:** `https://x.com/OzHalukcan`
- **Email:** `halukcansarioz19@gmail.com`

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---
⭐ If you like this project, don't forget to star the repository.
