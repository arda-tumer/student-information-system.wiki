# Student Information System — Wiki

This wiki documents the development of the **Student Information System**, a containerized C++ application using PostgreSQL, Docker, and CI/CD pipelines.

---

## :link: Wiki Pages

- :blue_book: **Week 1 — Project Planning & Environment Setup**
- :whale: **Week 2 — Docker Setup & Containerization** 
- :gear: **Week 3 — Application Development & Database Integration**
- :lock: **Week 4 — CI/CD, Docker Hardening & Final Deployment** 

> Each page tracks weekly goals, completed tasks, and technical decisions.

---

## :building_construction: Architecture Overview

```text
+---------------------+
|   User (CLI Input)  |
+----------+----------+
           |
           v
+---------------------+
|  C++ Application    |
|  (student_app)      |
|  libpqxx            |
+----------+----------+
           |
           v
+---------------------+
| PostgreSQL Database |
|   (students table) |
+---------------------+

Docker Compose Network
```
## :whale: Docker Services
|Service | Description|
|-- | --|
| app | C++ Student Management CLI
| db | PostgreSQL 15 database


## Weekly Meetings
- [Week 1](https://github.com/arda-tumer/student-information-system/wiki/Week-1-Meeting)
- [Week 2](https://github.com/arda-tumer/student-information-system/wiki/Week-2-Meeting)
- [Week 3](https://github.com/arda-tumer/student-information-system/wiki/Week-3-Meeting)
- [Week 4](https://github.com/arda-tumer/student-information-system/wiki/Week-4-Meeting)
## Reports
- [Week 1](https://github.com/arda-tumer/student-information-system/wiki/Week-1)
- [Week 2](https://github.com/arda-tumer/student-information-system/wiki/Week-2)
- [Week 3](https://github.com/arda-tumer/student-information-system/wiki/Week-3)
- [Week 4](https://github.com/arda-tumer/student-information-system/wiki/Week-4)
---

**Task Distribution:** [Roles](https://github.com/arda-tumer/student-information-system/wiki/Team-Roles)


