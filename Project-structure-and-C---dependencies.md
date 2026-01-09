# C++ Dependencies Research
## Objective
This page documents the C++ libraries, tools, and build systems selected for the Student Information System project.

## C++ Language Standard
- C++ 14.2.0
 (Minimum required: C++11)

## Database Connectivity
### Library: libpqxx

**Purpose:** PostgreSQL client library for C++

**Why libpqxx?**

- Official C++ client library for PostgreSQL

- Strong exception-based error handling

- Actively maintained and well-documented

## Build System
### Tool: CMake

**Purpose:** Build configuration and dependency management

**Why CMake?**

- Industry-standard build system for C++

- Works well with CI/CD pipelines

- Docker-friendly

- Separates build logic from source code

**Responsibilities**

- Configure compiler flags

- Link external libraries (libpqxx)

- Enable test builds

# Code Formatting and Style
## Tool: clang-format

**Purpose:** Enforce consistent coding style

**Benefits**

* Improves readability

* Reduces review overhead

* Encourages clean and maintainable code

## Docker Considerations

- All dependencies installed inside the Docker image

- No reliance on host-specific paths

- Ensures reproducible builds across environments

## Dependencies
* g++ 
* cmake 
* libpqxx-dev 
* clang-format


## Project Structure
```text
student-information-system/
├── .github/
│   ├── ISSUE_TEMPLATE/   # Issue templates
│   ├── templates/        # Other templates 
│   └── workflows/        # GitHub Actions CI/CD pipelines
├── include/              # Header files
├── src/                  # Source files
├── tests/                # Unit and integration tests
├── docker/               # Docker-related files
│   ├── Dockerfile        # C++ application container
│   ├── Dockerfile.db     # PostgreSQL container
│   ├── docker.env        # Docker environment variables
│   └── init.sql          # Initial database schema
├── docs/                 # Project documentation
├── CONTRIBUTING.md       # Contribution guidelines
├── docker-compose.yml    # Container orchestration
├── .dockerignore
├── .env
├── LICENSE               # MIT License
└── README.md             # Project overview
```