# LamCode — Learn • Animate • Master + Code

**Making programming interactive, visual, and engaging.**

LamCode is an interactive programming learning platform designed to make learning Data Structures and Algorithms (DSA) easier through a combination of structured lessons, visual animations, hands-on coding exercises, and assessments.
Instead of relying solely on traditional text-based tutorials, LamCode introduces an engaging, game-inspired learning experience that helps learners understand programming concepts step by step.

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Mobile Application | Flutter, Dart |
| Backend | Node.js, Express.js |
| Programming Language | Java |
| Database | PostgreSQL |
| AI Integration | Google Gemini API |
| Code Execution | Backend-based code execution service |
| API Communication | REST APIs |

## Architecture

LamCode follows a client-server architecture.

              LAMCODE
                 |
          Flutter Application
                 |
          REST API Integration
                 |
          Node.js / Express
                 |
       +---------+----------+
       |         |          |
    Database  AI Service  Code Execution
  PostgreSQL  Gemini API    Engine
```
## Project Structure
lamcode/
│
├── lib/
│   ├── screens/
│   ├── widgets/
│   ├── services/
│   ├── models/
│   └── main.dart
│
├── assets/
│   ├── images/
│   └── animations/
│
├── backend/
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   └── server.js
│
├── pubspec.yaml
└── README.md
```

*Note: The structure above illustrates the major application components; actual directories may vary as development progresses.*

## Getting Started

### Prerequisites

- Flutter SDK
- Dart SDK
- Node.js and npm
- PostgreSQL
- Android Studio or VS Code

### 1. Clone the Repository

```bash
git clone https://github.com/GargieJ/project_lamcode.git
cd project_lamcode
```

### 2. Set Up the Flutter Application

```bash
flutter pub get
flutter run
```

### 3. Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
npm install
```

Configure the required environment variables in a `.env` file, including database credentials and API keys.

Start the server:

```bash
npm start
```

*Ensure the backend URL in the Flutter application points to your running server.*


## Development

LamCode is being developed as a final-year undergraduate capstone project at MGM University.

The project focuses on combining software engineering, interactive learning, gamification, and AI-assisted education into a unified programming-learning platform.

---


