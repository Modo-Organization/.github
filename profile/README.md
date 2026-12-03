<p align="center">
  <img src="./banner.png" alt="modo" />
</p>

<h1 align="center">modo</h1>

<p align="center">
  <b>Take back control of your screen time.</b><br/>
  A habit-driven app control platform that helps you focus, build better digital habits, and stop mindless scrolling.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Type-Graduation%20Project-blueviolet?style=for-the-badge" alt="Graduation Project" />
  <img src="https://img.shields.io/badge/University-Cairo%20University-8B0000?style=for-the-badge" alt="Cairo University" />
  <img src="https://img.shields.io/badge/Faculty-Computers%20%26%20Artificial%20Intelligence-1F6FEB?style=for-the-badge" alt="Faculty" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/Backend-REST%20API-009688?style=flat-square" alt="REST API" />
  <img src="https://img.shields.io/badge/AI-LLM%20Integration-FF6F00?style=flat-square" alt="AI" />
</p>

---

## 📖 About

**modo** is a graduation project from the Faculty of Computers and Artificial Intelligence, Cairo University. It tackles smartphone overuse with a different approach from typical app blockers. Instead of only blocking apps on a timer, modo ties app access to real habits and tasks. You can lock distracting apps until you finish a task or habit, whether that task happens on your phone or in real life.

modo studies how each user interacts with their device, classifies apps automatically, and responds with graduated interventions, from a gentle reminder to full blocking. Every intervention is personalized to the user's own usage data rather than applied the same way to everyone.

## 🎯 The Problem

Most digital wellbeing tools fail for three reasons:

- **Blocking is binary.** Users either bypass the block immediately or uninstall the app that enforces it.
- **Rules are static.** A fixed 30-minute limit ignores context, habits, and how the user actually behaves.
- **Nothing rewards progress.** Users get restricted, but they have no reason to keep using the tool.

modo addresses each of these with habit-gated locking, personalized and graduated interventions, and a gamification layer built around streaks, points, and community.

## 💡 Core Concept

The core loop of modo is simple:

1. **Set a task.** The user creates a task, such as "finish 30 minutes of study" or "go to the gym," and defines its settings.
2. **Classify apps.** The user sorts apps into three lists:
   - **White list:** always allowed (e.g., Adobe tools for a designer).
   - **Black list:** always blocked during the task (e.g., Facebook, Instagram, TikTok).
   - **Gray list:** everything else. Gray apps are not fully blocked, but they trigger interventions according to the user's current level.
3. **Enforce gradually.** When a user opens a gray or black app, modo responds with an intervention level that escalates based on the user's behavior.
4. **Earn progress.** Completing tasks builds streaks and points, which unlock rewards and bypass allowances.

### Intervention Levels

Interventions follow a pyramid, from the lightest to the strongest:

| Level | Action | Purpose |
|-------|--------|---------|
| 1 | **Chatbot message** | A friendly nudge from the AI assistant |
| 2 | **Pop-up** | A visible reminder that interrupts the session |
| 3 | **Friction** | Extra steps to open the app (e.g., typing a reason, waiting a few seconds) |
| 4 | **Blocking** | The app is locked until the task is completed or an allowance is used |

The level a user reaches is determined by their behavior and their own history, and it can be modified when a task is edited or ended.

## ✨ Key Features

### 🔐 Account & Infrastructure
- **User authentication:** secure sign-up and login.
- **Remote server storage with offline caches:** data is stored on the server and cached locally so the app keeps working without a connection.
- **Cross-platform sync:** settings, tasks, and progress stay consistent across devices.

### 🛡️ App Control
- **Habit-gated app locking:** lock apps until a task or habit is done, whether that task is on the phone or offline.
- **Usage limits:** set daily or session limits for specific apps.
- **App categories:** white, gray, and black lists, with gray as the default for unclassified apps.
- **Graduated blocking levels:** chatbot message, pop-up, friction, and blocking.
- **Focus sessions:** Pomodoro-style sessions with a set task and lockdown.
- **Emergency bypass allowance:** a limited number of emergency bypasses per block. Extra bypasses cost points.
- **Prolonged scrolling detection:** detects when a user scrolls for long periods without meaningful interaction.
- **Personalized actions:** each intervention is chosen from the user's own data, not a fixed rule set.

### 📅 Habits & Planning
- **Task scheduling:** create repeatable tasks, each with its own white and black lists. Gray lists still apply to blocking levels.

### 🎮 Gamification
- **Streak tracking:** streaks grow when tasks are completed and are affected when the user's level stays constant or drops back to the base of the pyramid.
- **Streak freeze tokens:** a token preserves a streak after a missed day, so users are less likely to uninstall the app after their first lost streak.
- **Non-material rewards:** nicknames and badges, earned through streaks and points.

### 👥 Community
- **Groups and rankings:** create a group, invite users by username, and compare progress on a group leaderboard. Rankings can be filtered by points or streaks.
- **Achievement sharing:** share milestones to social media platforms.

### 🧠 AI
- **Usage analysis engine:** analyzes screen-on times, app opening periods, and navigation between apps.
- **Automatic app classification:** rules plus LLM, described in detail below.
- **AI habit analysis model:** identifies patterns in habits and usage over time.
- **Analytics-aware chatbot:** answers questions about the user's own usage and progress, and delivers Level 1 interventions.

### 📱 Experience
- **Home and lock screen widgets:** log habits quickly and view current streaks and focus status.
- **Weekly reports:** summaries of progress and usage.
- **Mindful pause prompt:** before opening a gray-list app, modo asks "Why are you opening it now?"
- **Admin dashboard (web):** monitors platform health, engagement, and AI performance.

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Clients["Client Applications"]
        direction TB
        Mobile["Mobile App (Android)<br/>─────────────<br/>Local cache<br/>Usage tracker<br/>Overlay engine"]
        Admin["Admin Web Dashboard"]
    end

    subgraph Backend["Backend Services"]
        API["Backend API<br/>─────────────<br/>Auth · Sync<br/>Analytics · Tasks"]
    end

    subgraph Data["Data Layer"]
        DB[("Database")]
    end

    subgraph AI["AI Services"]
        LLM["LLM Service<br/>─────────────<br/>App classifier<br/>Habit analysis<br/>Chatbot"]
    end

    Mobile <-->|"Sync & API calls"| API
    Admin -->|"Aggregated, anonymized data"| API
    API -->|"Read / Write"| DB
    API -->|"Classify apps, analyze habits, chat"| LLM

    classDef client fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D47A1
    classDef service fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
    classDef data fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px,color:#E65100
    classDef ai fill:#F3E5F5,stroke:#6A1B9A,stroke-width:2px,color:#4A148C

    class Mobile,Admin client
    class API service
    class DB data
    class LLM ai
```

- **Mobile app:** collects usage events, applies interventions, caches data offline, and syncs with the server when online.
- **Backend API:** handles authentication, data sync, analytics processing, task and group management, and LLM calls.
- **LLM service:** powers app classification, habit analysis, and the chatbot.
- **Admin dashboard:** reads aggregated, anonymized data for monitoring.

## 📊 Analytics & Dashboard

The admin dashboard monitors the platform across eight sections:

| Section | What It Measures | Why It Matters |
|---------|------------------|----------------|
| **User Growth & Retention** | New registrations, DAU/MAU, day 1/7/30 retention, churn | Shows whether users stay engaged |
| **Usage Behavior** | Average daily screen time, scrolling session length, time share per app category | Primary effectiveness measure: change in prolonged scrolling |
| **Intervention Effectiveness** | Interventions per level, close or bypass rate after each level | Shows which intervention levels actually work |
| **Habit & Streak Performance** | Habit completion rate, average streak length, streak breaks, verification success by method | Finds habits and verification methods that fail often |
| **Gamification & Engagement** | Rewards earned by type, milestone distribution, feature usage | Measures what motivates users |
| **Groups & Community** | Groups created, average group size, complaints by topic, positive vs. negative reactions | Tracks social adoption and community issues |
| **Chatbot & AI Performance** | Sessions per user, messages per session, ratings, classification source (KB vs. LLM), LLM latency and cost | Controls AI quality and external API cost |
| **System Health & Sync** | Sync failures, offline queue age, API error rate, crash rate, version distribution | Detects technical problems early |

The user-facing dashboard shows per-app usage over time, total device usage, points per day, and a list of apps that exceeded their limits.

## 👥 Team Members and Responsibilities

| Member | Responsibility |
|---|---|
| <a href="https://github.com/Mahmoudabdelaziz-2004"><img src="https://github.com/Mahmoudabdelaziz-2004.png" width="60px;" alt="Mahmoud Abdelaziz"/><br/><sub><b>Mahmoud Abdelaziz</b></sub></a><br/>[LinkedIn](https://www.linkedin.com/in/mahmoud-abdelaziz-240012347) | Data Scientist <br/> AI Engineer |
| <a href="https://github.com/Marwan-Hussein"><img src="https://github.com/Marwan-Hussein.png" width="60px;" alt="Marwan Hussein"/><br/><sub><b>Marwan Hussein</b></sub></a><br/>[LinkedIn](https://www.linkedin.com/in/marwanhussein9) | Fullstack Developer |
| <a href="https://github.com/mohamedahmed2005"><img src="https://github.com/mohamedahmed2005.png" width="60px;" alt="Mohamed Ahmed"/><br/><sub><b>Mohamed Ahmed</b></sub></a><br/>[LinkedIn](https://www.linkedin.com/in/mohamed-ahmed-ba0815307) | Mobile Developer |
| <a href="https://github.com/Mohammed-3tef"><img src="https://github.com/Mohammed-3tef.png" width="60px;" alt="Mohammed Atef"/><br/><sub><b>Mohammed Atef</b></sub></a><br/>[LinkedIn](https://www.linkedin.com/in/mohammed-atef-abd-elkader) | Backend Developer |
| <a href="https://github.com/Eng-M0stafaEhab"><img src="https://github.com/Eng-M0stafaEhab.png" width="60px;" alt="Mustafa Ehab"/><br/><sub><b>Mustafa Ehab</b></sub></a><br/>[LinkedIn](https://www.linkedin.com/in/mustafa-ehab-aql) | Data Engineer <br/> AI Engineer |
| <a href="https://github.com/mostafa-mahmoud-fathy"><img src="https://github.com/mostafa-mahmoud-fathy.png" width="60px;" alt="Mostafa Mahmoud"/><br/><sub><b>Mostafa Mahmoud</b></sub></a><br/>[LinkedIn](https://www.linkedin.com/in/mostafa-mahmoud-51b101324) | Mobile Developer |

**Supervisor:** *Dr. Shimaa Galal* <br/>
**Faculty of Computers and Artificial Intelligence, Cairo University**, Class of 2027

---

<p align="center">Made with ❤️ by the modo team</p>
