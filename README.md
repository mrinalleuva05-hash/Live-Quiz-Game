# 🎮 Live Quiz Game

A Real-Time Multiplayer Quiz Application built using Python, Django, Django Channels, WebSockets, and Redis.

## 📌 Project Overview

Live Quiz Game is a real-time multiplayer quiz platform where thousands of players can participate in a live quiz simultaneously.

A host creates a quiz and shares a unique quiz code with players. Players join the quiz and answer multiple-choice questions within a 10-second time limit.

The system calculates scores based on answer correctness and response speed. A live leaderboard updates after every question.

## ✨ Features

- User Registration and Login
- Host Dashboard
- Create and Manage Quizzes
- Unique Quiz Code Generation
- Real-Time Question Broadcasting
- 10-Second Countdown Timer
- Automatic Score Calculation
- One Answer Per Player
- Live Leaderboard
- Player Reconnection Support
- Responsive User Interface

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend Programming |
| Django | Web Framework |
| Django Channels | Real-Time Communication |
| WebSockets | Live Updates |
| Redis | Shared Real-Time State |
| HTML | Page Structure |
| CSS | Styling |
| Bootstrap | Responsive UI |
| JavaScript | Frontend Interactions |
| SQLite | Development Database |
| PostgreSQL | Production Database |

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Live-Quiz-Game.git
```

### 2. Navigate to Project Directory

```bash
cd Live-Quiz-Game
```

### 3. Create Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Apply Database Migrations

```bash
python manage.py migrate
```

### 7. Create Superuser

```bash
python manage.py createsuperuser
```

### 8. Run the Application

Use the project's configured ASGI server command. For example:

```bash
daphne -b 127.0.0.1 -p 8009 live_quiz.asgi:application
```

Open your browser:

```text
http://127.0.0.1:8009/
```

Note: Configure Redis and the required environment variables before running the real-time production configuration. The ASGI module path and commands must match the actual project structure.

## 🎯 How It Works

1. Host registers and logs in.
2. Host creates a quiz and adds questions.
3. Players join using a unique quiz code.
4. Host starts the quiz.
5. Questions are broadcast to connected players.
6. Players answer within 10 seconds.
7. The backend validates answers and calculates scores.
8. The leaderboard updates after each question.
9. Final results display the winner.

## 🏗️ System Scalability

The application is designed with an architecture intended to scale toward 100,000 concurrent players.

Key considerations:

- Horizontally scaled ASGI workers.
- Redis-based shared state and channel communication.
- PostgreSQL for persistent storage.
- Load balancing for incoming connections.
- Server-side timer and answer validation.
- Database indexing and optimized queries.

**Note:** Support for 100,000 concurrent players has not been verified unless backed by actual load-testing results.

## 📂 Project Structure

```text
Live-Quiz-Game/
│
├── accounts/
├── quiz/
├── templates/
├── static/
├── live_quiz/
├── manage.py
├── requirements.txt
├── README.md
├── DESIGN.md
└── .gitignore
```

## 🔮 Future Improvements

- Advanced analytics dashboard.
- Quiz history and player statistics.
- Multiple quiz categories.
- Improved anti-cheating mechanisms.
- Production load testing.
- Cloud deployment.

## 👩‍💻 Author

Developed as a Full Stack Web Development Project.

**Technologies:** Python | Django | WebSockets | Redis | HTML | CSS | JavaScript

## 📄 License

This project is developed for educational and demonstration purposes.
