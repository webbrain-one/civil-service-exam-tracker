

<p align="center">
  <h1 align="center">Civil Service Exam Learning Tracking System</h1>
  <p align="center"><em>Transform fragmented self-study into a quantifiable, trackable preparation rhythm</em></p>
  <p align="center">A lightweight preparation tool for civil service exams, targeted at college freshmen and sophomores. The system revolves around a "Goal → Plan → Practice → Feedback" closed loop: after users set their preparation goals, it automatically generates daily study plans, allows practice in a <strong>200-question bank</strong>, identifies weak areas based on accuracy rates, and provides personalized resources and similar question recommendations. Tech stack: <strong>Flask + MySQL + Vanilla HTML/CSS/JS</strong>, frontend-backend separation, out-of-the-box ready, polished specifically for course project defense.</p>
</p>

<p align="center">
  <img src="assets/images/readme/banner.png" alt="Civil Service Exam Learning Tracking System Banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/课程设计-已完成-059669?style=for-the-badge&labelColor=0f172a" alt="Course Project Status">
  <img src="https://img.shields.io/badge/后端-Flask%203.0-3B82F6?style=for-the-badge&labelColor=0f172a" alt="Backend">
  <img src="https://img.shields.io/badge/数据库-MySQL%208.0-3B82F6?style=for-the-badge&labelColor=0f172a" alt="Database">
  <img src="https://img.shields.io/badge/前端-HTML%2FCSS%2FJS-F59E0B?style=for-the-badge&labelColor=0f172a" alt="Frontend">
  <img src="https://img.shields.io/badge/题库-200%20题-8B5CF6?style=for-the-badge&labelColor=0f172a" alt="Question Bank">
  <a href="https://github.com/Aafff623/civil-service-exam-tracker"><img src="https://img.shields.io/github/stars/Aafff623/civil-service-exam-tracker.svg?style=for-the-badge&labelColor=0f172a" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="#功能">Features</a> · <a href="#演示">Demo</a> · <a href="#快速开始">Quick Start</a> · <a href="#架构">Architecture</a> · <a href="#api-参考">API Reference</a> · <a href="#路线图">Roadmap</a> · <a href="#文档">Documentation</a> · <a href="#许可证">License</a>
</p>

---

## Why This System is Needed

Civil service exam content is extensive and the preparation cycle is long. College students studying on their own commonly face:

- Lack of systematic planning, reviewing content in a fragmented manner
- Difficulty quantifying progress, unsure of "how far they've gotten and how well they're learning"
- Hard to identify weak areas, spending time on topics already mastered
- Scattered materials, not knowing what questions to practice or resources to review next

**Core System Loop:**

| Component | Responsibility |
| -------------- | -------------------------------- |
| User & Goals | Set exam type, start/end dates, daily available time |
| Plan Generation Engine | Generate daily study tasks based on preparation cycle and weaknesses |
| Question Bank & Practice | Answer 200 single/multiple choice & true/false questions, record results |
| Progress Statistics | Completion rate, accuracy rate, identify weaknesses by subject |
| Recommendation Engine | Rule-driven, recommends resources and similar questions for the lowest-accuracy subjects |
| Question Explanation & Q&A | Display explanations + comments (rule-based auto-replies) |

```text
Set Learning Goal → Generate Daily Plan → Practice & Answer Questions → Statistics & Weakness Identification
  → Personalized Recommendations → Question Explanations & Q&A
```

---

## Features

| Feature | Description |
| ------------------- | ------------------------------ |
| **User & Account** | Registration, login (Session/Cookie auth), personal info & learning goal setting |
| **Exam Resource Management** | 23 preparation resources, supports filtering by subject/type and viewing details |
| **Smart Study Plan** | Generates daily tasks based on cycle & weaknesses, supports marking tasks as complete |
| **Question Bank & Practice** | 200 questions (single/multiple/true-false), supports filtering by subject, question type, linked resource |
| **Learning Progress Tracking** | Completion rate, accuracy rate statistics & chart visualization |
| **Personalized Recommendations** | Recommends resources & similar questions based on weaknesses (accuracy + subject weight) |
| **Question Explanation & Q&A** | Display explanations + Q&A comments, rule-based auto-replies |

**Business Boundaries (Out of scope):** Real exam registration, payment/subscription system, real-time sync across multiple devices, AI-model-driven smart recommendations, native mobile App. The course project focuses on the learning loop itself; rule-based recommendations are sufficient to demonstrate full value.

---

## Demo

### Demo Accounts

After startup, visit `http://localhost:8080/login.html`. The password for all accounts below is `123456`:

| Username | Role | Description |
| -------- | ---- | -------------------- |
| **root** | admin | Most complete data, **highly recommended for defense demo** |
| testuser1 | user | Has complete plans & answer records |
| testuser2 | user | Close to a new user's empty state |
| testuser3 | user | Few answers, ideal for demonstrating weakness recommendations |

> Recommended Demo Path: Login → Exams & Resources → Resource Details → Start Practice → Learning Statistics → Learning Recommendations, completing the full learning loop in a single flow.

### Showcase — System UI

Real system screenshots (click thumbnails to enlarge):

| | | |
|:---:|:---:|:---:|
| [![Login](assets/images/showcase/showcase-login.png)](assets/images/showcase/showcase-login.png)<br><br>**Login / Register**<br>Session Auth · Branded Login Page | [![Exam Resources](assets/images/showcase/showcase-resources.png)](assets/images/showcase/showcase-resources.png)<br><br>**Exam Resources**<br>23 Resources · Subject / Type Filtering | [![Study Plan](assets/images/showcase/showcase-plan.png)](assets/images/showcase/showcase-plan.png)<br><br>**Study Plan**<br>Daily Tasks Generated by Cycle & Weaknesses |
| [![Question Bank Practice](assets/images/showcase/showcase-qa.png)](assets/images/showcase/showcase-qa.png)<br><br>**Question Bank Practice**<br>200 Questions · Single / Multiple / True-False | [![Learning Statistics](assets/images/showcase/showcase-statistics.png)](assets/images/showcase/showcase-statistics.png)<br><br>**Learning Statistics**<br>Completion Rate · Accuracy · Weakness Identification | [![Personalized Recommendations](assets/images/showcase/showcase-recommendations.png)](assets/images/showcase/showcase-recommendations.png)<br><br>**Personalized Recommendations**<br>Resources & Questions for Weakest Subjects |
| [![Personal Center](assets/images/showcase/showcase-profile.png)](assets/images/showcase/showcase-profile.png)<br><br>**Personal Center**<br>Personal Info & Learning Goals | [![Learning Dashboard](assets/images/showcase/showcase-dashboard.png)](assets/images/showcase/showcase-dashboard.png)<br><br>**Learning Dashboard**<br>Overview of Goals, Progress, Q&A Data | |

### Defense Materials

| Material | Path |
|---|---|
| Defense PPT | [`assets/theme/ppt/公务员考试学习跟踪系统答辩.pptx`](assets/theme/ppt/公务员考试学习跟踪系统答辩.pptx) |
| Phase Reports (Week 1 / 2 / 3) | [`assets/theme/ppt/`](assets/theme/ppt/) |
| Key Decisions | [`docs/adr/0001-key-decisions.md`](docs/adr/0001-key-decisions.md) |

---

## Quick Start

### Method 1: One-Click Demo Without Database (Recommended for Defense/Switching Machines)

If the target machine lacks MySQL, or you only need to quickly demo frontend interactions, you can directly use **Mock Mode**:

```powershell
# Windows: Double-click to run
quickstart-mock.bat

# Or manually start the frontend static server
cd frontend
python -m http.server 8080
```

Open browser to `http://localhost:8080/login.html?mock=1`, account `root / 123456`.  
No MySQL installation or Flask startup required. Frontend Mock fallback covers all pages and core interactions (resource browsing, plan check-ins, question bank practice, statistics, recommendations, etc.).

### Method 2: Full Frontend-Backend Startup

#### Prerequisites

| Component | Version Recommendation | Notes |
|------|----------|------|
| Python | 3.10+ | Runs Flask backend |
| MySQL | 8.0+ | Local or remote |
| Git | Any recent version | Clone code & sync updates |
| Modern Browser | Chrome / Edge / Firefox | Access frontend pages |

> Dependencies are pure Python packages (Flask, PyMySQL, etc.), usually **no** C++ Build Tools required.

#### 3 Steps to Run

```powershell
# 1. Get the code
git clone https://github.com/Aafff623/civil-service-exam-tracker.git
cd civil-service-exam-tracker

# 2. Configure MySQL (copy template & fill password)
copy backend\.env.example backend\.env
#   Edit backend\.env: MYSQL_PASSWORD=your_password

# 3. Install dependencies + initialize database (drops & recreates tables, imports 200 questions + 23 resources)
cd backend
python -m pip install -r requirements.txt
python init_db.py
```

#### Startup Commands (Two Terminals)

```powershell
# Terminal A — Backend (Port 5001)
cd backend
python app.py

# Terminal B — Frontend Static Site (Port 8080)
cd frontend
python -m http.server 8080
```

Open browser:

| URL | Description |
|------|------|
| http://localhost:8080/login.html | Login Page (`root / 123456`) |
| http://localhost:5001/api/health | Backend Health Check |

<details>
<summary>Defense Machine Cross-Machine Verification Checklist</summary>

#### Mock Mode Quick Verification (No MySQL)

- [ ] Double-click `quickstart-mock.bat` to start frontend, automatically opens browser
- [ ] Visit `http://localhost:8080/login.html?mock=1` to open login page
- [ ] Login with `root / 123456`, enter dashboard
- [ ] Question bank & practice page: filtering by "Single / Multiple / True-False" all show questions
- [ ] True/False options display as "True / False", scoring works normally after submission
- [ ] Complete plan tasks, view statistics, browse recommendations page without errors

#### Full Environment Verification (MySQL + Flask)

- [ ] Install Python 3.10+, MySQL 8.0+, Git
- [ ] `git clone` this project
- [ ] Copy `backend/.env.example` → `backend/.env` and fill MySQL password
- [ ] `cd backend && python -m pip install -r requirements.txt`
- [ ] `cd backend && python init_db.py` succeeds, outputs database name & SQL path
- [ ] Start backend `python app.py`, confirm listening on 5001
- [ ] Start frontend `python -m http.server 8080`, confirm listening on 8080
- [ ] Visit `http://localhost:5001/api/health` returns success
- [ ] Visit `http://localhost:8080/login.html` opens login page
- [ ] Login with `root / 123456`, complete "Resources → Practice → Statistics → Recommendations" flow

</details>

<details>
<summary>Daily Maintenance Standards</summary>

| Operation | Command | Description |
|------|------|------|
| Reset Database | `cd backend && python init_db.py` | Clears data & re-imports seeds |
| Audit Question Distribution | `cd backend && python _audit_questions.py` | View question count per subject/type |
| Regenerate Question SQL from HTML | `cd backend && python seed_questions_from_html.py && python patch_init_db.py` | Updates `db/seed/init_db.sql` |
| Sync Modified Questions to Defense Machine | `git add db/seed/init_db.sql && git commit && git push` | Defense machine `git pull` then re-run `init_db.py` |

**Important Reminders:**

- The sole data source for demo data is `db/seed/init_db.sql`. **Do not** copy local MySQL data files to another machine.
- Backend `backend/database.db` is in `.gitignore` and will not be committed.
- After modifying table structures, you must re-run `init_db.py`.

</details>

<details>
<summary>Frequently Asked Questions (FAQ)</summary>

**Q: Question bank is empty after switching machines?**
A: `python init_db.py` was not executed, or `.env` points to the wrong database. After login, check if `GET /api/questions` returns data.

**Q: Frontend opens but APIs return 401 / cannot connect?**
A: Confirm backend is running on 5001; `API_BASE_URL` in `frontend/js/api.js` is set to `http://localhost:5001/api`.

**Q: Modified questions aren't updated on another machine?**
A: You must commit and push `db/seed/init_db.sql`. The other machine should `git pull` and re-run `init_db.py`.

**Q: Do I need SQLite?**
A: No. Current stack is **MySQL + PyMySQL**.

</details>

---

## Architecture

```text
Frontend (Vanilla HTML/CSS/JS, :8080)
  → Flask REST API (:5001)
    → Auth / Session Authentication (filesystem session, scrypt password hashing)
    → Blueprints: resources · subjects · questions · answers
                  plans · progress · recommendations · comments
    → MySQL 8.0 (PyMySQL)
    → Unified Response { success, data, message }
```

| Layer | Tech | Run |
| -------- | ------------------------------------------------ | ----------------------------- |
| Frontend | Vanilla HTML/CSS/JS (No Framework) | `python -m http.server 8080` |
| Backend | Python · Flask 3.0 · Flask-Cors · Session Auth | `python app.py` (Port 5001) |
| Database | MySQL 8.0+ · PyMySQL | `init_db.py` one-click seed import |

**Key Principles:**

- Personal plans, answers, and progress data require login (Session/Cookie Auth)
- One user can only have one active study plan at a time; regenerating overwrites the old one
- Weakness identification only activates when a subject has **≥ 5** answered questions
- Recommendations prioritize the subject with the lowest accuracy (rule-driven, not ML)
- Passwords are stored using **scrypt** hashing, plaintext is never saved

Domain vocabulary and business rules are detailed in [`CONTEXT.md`](CONTEXT.md).

---

## API Reference

Unified prefix `/api`, unified response format `{ success, data, message }`.

### Auth & User

| Endpoint | Method | Description |
| ----------------------------------- | ------ | --------------------------- |
| `/api/auth/register` | POST | Register |
| `/api/auth/login` | POST | Login (Writes Session) |
| `/api/auth/logout` | POST | Logout |
| `/api/auth/me` | GET | Current Logged-in User |

### Resources · Subjects · Question Bank

| Endpoint | Method | Description |
| ----------------------------------- | ------ | --------------------------- |
| `/api/resources` | GET | Resource List (Subject / Type Filtering) |
| `/api/resources/{id}` | GET | Resource Details |
| `/api/subjects` | GET | Subject List |
| `/api/questions` | GET | Question List (Subject / Type / Resource Filtering) |
| `/api/questions/{id}` | GET | Question Details |
| `/api/answers` | POST | Submit Answer & Grade |
| `/api/answers/history` | GET | Answer History |

### Plans · Progress · Recommendations · Q&A

| Endpoint | Method | Description |
| ----------------------------------- | ------ | --------------------------- |
| `/api/plans/goal` | GET/POST | Read / Set Learning Goal |
| `/api/plans/generate` | POST | Generate Study Plan |
| `/api/plans/items` | GET | Daily Plan Items |
| `/api/plans/items/{id}` | PATCH | Mark Plan Item as Complete |
| `/api/progress` | GET | Learning Progress Statistics |
| `/api/recommendations` | GET | Weakness Recommendations (Resources + Similar Questions) |
| `/api/comments` | GET/POST | Question Q&A Comments |
| `/api/health` | GET | Health Check |

Source of truth: `backend/routes/*.py` · `backend/models.py` · `backend/init_db.py`

<details>
<summary>curl Verification Examples (Local)</summary>

Health check (no login required):

```powershell
curl.exe http://localhost:5001/api/health
```

Login & save session cookie, then read current user:

```powershell
curl.exe -c cookies.txt -X POST http://localhost:5001/api/auth/login -H "Content-Type: application/json" -d "{\"username\":\"root\",\"password\":\"123456\"}"
curl.exe -b cookies.txt http://localhost:5001/api/auth/me
```

Fetch question list with session:

```powershell
curl.exe -b cookies.txt http://localhost:5001/api/questions
```

</details>

---

## Roadmap

| Phase | Status | Key Points |
| ----------- | ----------- | ----------------------------------------------------------- |
| **Core Modules** | ✅ Completed | All 7 major modules implemented & integrated |
| **Data & Demo** | ✅ Completed | 200 Questions + 23 Resources Seeds; Full API Integration + Playwright Smoke Tests Passed |
| **Cross-Machine Deployment** | ✅ Completed | One README completes clone → config → startup → acceptance |
| **Defense Verification** | 🔜 In Progress | Cross-machine defense verification + Centralized Review (User-led) |
| **Optional Optimizations** | 🔜 Optional | Dashboard timeline connects to resource API · AI Q&A connects to real LLM · Emoji icons replaced with SVG |

---

## Documentation

| Document | Description |
|---|---|
| [`PRD-civil-service-exam-tracker.md`](PRD-civil-service-exam-tracker.md) | Product Requirements Document |
| [`CONTEXT.md`](CONTEXT.md) | Domain Vocabulary & Business Rules |
| [`CLAUDE.md`](CLAUDE.md) | Project Collaboration Standards |
| [`AGENTS.md`](AGENTS.md) | Agent Collaboration & API Route Map |
| [`docs/adr/0001-key-decisions.md`](docs/adr/0001-key-decisions.md) | Key Tech & Process Decisions (MySQL / Rule Recommendations / Mock) |
| [`docs/glossary/terms.md`](docs/glossary/terms.md) | Glossary Quick Reference (CN/EN) |
| [`assets/theme/ppt/`](assets/theme/ppt/) | Phase Reports & Defense PPT |

**Documentation Discipline:** `README.md` is the project entry point; `docs/` holds text docs & PPTs; demo data's sole source is `db/seed/init_db.sql`; API facts are governed by `backend/routes/*.py` & `backend/models.py`.

---

## Privacy & Security

This project is a course project demo system. All data is stored locally in MySQL by default. The `users` table password uses **scrypt** hashing, plaintext is not saved. Do not use the demo environment directly for production scenarios, and do not commit `.env` or any real credentials.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Aafff623/civil-service-exam-tracker&type=Date)](https://star-history.com/#Aafff623/civil-service-exam-tracker&Date)

## License

This project is a **course design work**, intended solely for teaching demos and study exchange, not for commercial use.

---

> Course project is entering the final phase: feature development is complete. Remaining work includes cross-machine defense verification, centralized review, and optional minor optimizations.
