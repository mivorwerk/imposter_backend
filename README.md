# 🎭 Imposter Game — Backend

This repository contains the backend service for the Imposter Game, a social deduction web game inspired by Codenames and Skribbl.io.  

Players receive words, one (or more) become imposters with a slightly different word, and everyone must talk and guess who the imposters are!

---

## 🧩 Tech Stack

| Layer | Technology |
|--------|-------------|
| **Language** | Java 17 |
| **Framework** | Spring Boot 3 (Web, WebSocket, Data JPA, Security) |
| **Database** | SQLite (lightweight embedded DB) |
| **Build Tool** | Maven |
| **CI/CD** | GitHub Actions |
| **Containerization (future)** | Docker & Docker Compose |
| **Deployment (future)** | Cloud-based (Render, Fly.io, or AWS) |

---

## 🗂 Project Structure

```plaintext
src/
 └── main/java/com/imposter/game/
      ├── config/        # WebSocket config, DB config, etc.
      ├── controller/    # REST + WebSocket endpoints
      ├── model/         # Entities (Player, Game, etc.)
      ├── repository/    # JPA repositories
      ├── service/       # Game logic services
      └── ImposterGameApplication.java

 └── main/resources/
      ├── application.properties
      └── static/        # (Not heavily used, frontend served separately)
