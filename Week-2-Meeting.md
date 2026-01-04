## Meeting Information
- **Week:** 2
- **Date:** 27/12/2025
- **Topic:** Docker Container Creation
- **Communication:** Online
## Objectives
* PostgreSQL Docker container configuration.
* C++ application Dockerfile creation.
* Inter-container network communication.
* Docker Compose file.
* Docker Hub: Push initial images to Docker Hub.
* Plan CI implementation.
## Discussion Summary
### PostgreSQL Docker Container Configuration
- **Official PostgreSQL Docker** image will used as the base.
- Environment variables will be defined in the **Docker Compose file**.
- **Docker volume** will be used to persist database data.
### C++ Application Dockerfile Creation
- A **Dockerfile** will be created for the C++ application.
### Inter-Container Network Communication
* For container communication, **Docker Compose** will be used.
* The C++ application will connect to PostgreSQL via **docker-compose.yml** as the database host.
### Docker Compose File
- A docker-compose.yml file will be created to orchestrate: **PostgreSQL container**, **C++ application container**.
### Docker Hub Publishing
* Each team member confirmed having a Docker Hub account created with a school email address.
* The plan is to push **PostgreSQL container** image & **C++ application container image**
* All images will be _publicly accessible_.
* Docker Hub repository links will be added to the **README.md** file.
### CI Implementation Planning
* **GitHub Actions** was confirmed as the CI platform.
* Initial CI steps will include: **Build verification** & **Docker image build**.
* CI pipelines will be further developed to include tests.
* CI checks will be required before merging Pull Requests.

### Task Planning
| Task | Owner | Role |
| :---- | :-----: | :----: |
| Configure PostgreSQL container | Arda Tümer | Docker & DevOps Engineer |
| Create C++ application Dockerfile | Arda Tümer | Docker & DevOps Engineer |
| Write docker-compose.yml | Arda Tümer | Docker & DevOps Engineer |
| Push images to Docker Hub | Arda Tümer | Docker & DevOps Engineer |
| Track progress & update reports | Arda Tümer | Project Manager |
| C++ Database connection test (Sanity check) | Mahammad Hasanli | C++ Developer |