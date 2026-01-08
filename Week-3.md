# Week 3 — Application Development
## Database Integration
* [x] PostgreSQL database schema finalized.
* [x] init.sql updated with students table.
* [x] Environment variables integrated into C++ application.
* [x] Secure database credentials externalized via docker.env.
* [x] PostgreSQL health check verified.
* [x] Persistent database volume validated.

## Application Development

* [ ] C++ database connection implemented using libpqxx.
* [x] Student data model created.
* [x] CRUD operations implemented:
  * [x] Add student
  * [x] List students
  * [x] Update student
  * [x] Delete student
* [x] CLI interface implemented.
* [ ] Input validation and basic error handling added.

## Docker Hub
* [x] C++ application image pushed to Docker Hub.
* [x] PostgreSQL image pushed to Docker Hub.

## GitHub Activity
* [x] Docker-related issues opened and tracked.
* [x] Feature branch created for Docker setup.
* [x] Code review completed and merged into develop.

## Status
Week 2 goals completed except **database connection**

**Docker setup successfully established. :shipit:**

## Team Member Contribution Analysis
### Project Manager – arda-tumer.
- Managed GitHub issues and PRs.

### Docker & DevOps Engineer – arda-tumer
- Created Dockerfiles for application and database.
- Configured Docker Compose orchestration.
- Set up Docker Hub repositories and pushed images.
- Validated container startup and logs.

### C++ Developer – MahammadHasanli1
- Student data model created.
- CRUD operations implemented.
- CLI interface implemented.

### Summary

Week 3 work focused on implementing database connectivity, making code & security improvements on docker and CI expansion. Application is successfully running without any error and verified with health-checks, test and CI pipelines. The project is ready for finalization in Week 4.. However because of some holdups we have to work on week 3 & 4 simultaneously to catch up with weekly schedule.