# Week 4 — CI/CD, Docker Hardening & Finalization

## Docker & Deployment

* [x] Application container runs as non-root user.
* [x] Docker security hardening applied:
  * [x] Dropped all Linux capabilities.
  * [x] Enabled `no-new-privileges`.
  * [x] Read-only root filesystem.
* [x] tmpfs-based logging implemented for runtime safety.
* [x] Docker health check added for application container.
* [x] PostgreSQL service dependency enforced using health checks.
* [x] Resource limits configured (CPU & memory).

---

## Application Stability & Hardening

* [x] Centralized logging mechanism implemented.
* [x] Application start, CRUD operations, and errors logged.
* [x] Exception handling added for all database operations.
* [x] Transaction rollback implemented on failure.
* [x] User-friendly error messages displayed in CLI.
* [x] Internal errors logged for debugging purposes.

---

## Input Validation & Data Handling

* [x] Empty input validation added.
* [x] Email format validation implemented.
* [x] Department names updated to support whitespace (e.g., "Computer Engineering").
* [x] Invalid user input handled gracefully.
* [x] Application prevented from crashing on invalid input.

---

## Interactive CLI Behavior

* [x] Menu-based CLI stabilized.
* [x] Known limitation documented:
  * `docker compose up` is non-interactive by default.
  * `docker compose run app` required for interactive execution.

---

## Docker Hub

* [x] Docker images built successfully via CI.
* [x] Image tagging strategy validated.
* [ ] Final Docker Hub image tagging and push (planned).

---

## GitHub Activity

* [x] Docker permission and logging issues tracked.
* [x] Multiple fixes merged into `develop`.
* [x] Stable configuration merged into `main`.

---

## Status

Week 4 objectives **largely completed**.

Remaining work:
- Final Docker Hub image tagging and publishing
- Polishing application code.
- Adding some more to CI pipelines.
- Visual improvements on menu.
- More unit test.

**Project is production-ready and stable. :rocket:**

---

## Team Member Contribution Analysis

### Project Manager – arda-tumer
- Planned CI/CD strategy.
- Tracked Docker, logging, and runtime issues.
- Coordinated merges and weekly progress.

### Docker & DevOps Engineer – arda-tumer
- Implemented CI pipelines.
- Hardened Docker security configuration.
- Resolved logging and permission issues.
- Validated PostgreSQL health checks and startup order.
- Implemented logging and error handling.

### C++ Developer – MahammadHasanli1
- Implemented database connecticity.
- Added unit test.
- Made CLI based menu.
- Implemented pre-database operations with arrays before 
database connectivity allowed us to developed without it. Until we could resolve our problems.

---

## Summary

Week 4 focused on stabilizing the system for final delivery.  
CI pipelines ensure consistent builds, Docker hardening improves security, and logging & exception handling significantly increase application robustness.  

Despite interactive limitations of Docker Compose, the application is verified through CI and manual runs.  
The project is now ready for final documentation and Docker Hub publishing.
