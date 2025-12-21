# Team Roles and Detailed Task Distribution

## Student 1: Project Manager (Team Leader)
### GitHub Username: arda-tumer
### Responsibilities:
**1. GitHub Repository Management:**
- Create repository and add team members
- Branch strategy: main, develop, feature/*
- Create and manage GitHub Projects board
- Create milestones and issues

**2. Weekly Reporting:**
- Weekly activity report by Monday 23:59 (to GitHub Wiki)
- Team member contribution analysis
- Project progress status

**3. Code Review Management:**
- Review all Pull Requests
- Create review templates
- Resolve merge conflicts

**4. Documentation:**
- README.md (main page)
- MANUAL.md (user manual)
- NSTALL.md (installation documentation)
- CONTRIBUTING.md (contribution guide)

**5. Communication and Coordination:**
- Weekly meeting notes (GitHub Wiki)
- Decision log

## Student 2: Docker and DevOps Engineer
### GitHub Username: arda-tumer
### Responsibilities:
**1. Docker Infrastructure:**

- Dockerfile (for C++ application)
- docker-compose.yml (all services)
- Dockerfile.db (for PostgreSQL if needed)
- .dockerignore file

**2. GitHub Actions CI/CD:**
- .github/workflows/ci.yml (Continuous Integration)
- .github/workflows/docker-build.yml
- Test automation

**3. Container Orchestration:**
- Volume management
- Network configuration
- Environment variables management
- Health check implementation

**4. Performance and Monitoring:**
- Container resource limits
- Log management
- Docker Hub/GitHub Packages integration

**5. Docker Hub Requirement (MANDATORY):**
- Create Docker Hub account with school email
- Push PostgreSQL container image to Docker Hub
- Push C++ application container image to Docker Hub
- Images must be publicly accessible
- Include Docker Hub links in README.md

## Student 3: C++ Developer
### GitHub Username: MahammadHasanli1
### Responsibilities:
- **C++ Application Development:**
- src/ directory structure and organization
- Create CMakeLists.txt or Makefile
- Database connection layer (libpqxx)
- CRUD operations implementation
- include/ - Header files
- src/ - Source files
- tests/ - Unit tests
- Code formatting (clang-format)
- Memory leak checking
- **Database Operations:**
- PostgreSQL connection
- Transaction management
- Error handling and exception handling
- Input validation
- **Test Development:**
- Unit tests
- Integration tests
- Test coverage report
- **Docker Hub Requirement (MANDATORY):**
- Collaborate with Student 2 on Docker image creation
- Test application Docker image locally
- Verify Docker image functionality
- Update documentation with Docker Hub information