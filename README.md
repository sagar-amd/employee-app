# Employee Management Application

A containerized Employee Management Web Application built using Python Flask, PostgreSQL and Docker.

This project demonstrates application development, database integration, Docker containerization, GitHub version control and deployment on Ubuntu Linux.

---

## 1. Project Overview

The Employee Management Application provides a web interface for managing employee information.

The application uses Flask as its backend framework and PostgreSQL for database management. Docker and Docker Compose are used to containerize and deploy the application.

### Application Preview

<!-- Add your application homepage screenshot here -->

![Employee Application Homepage](docs/screenshots/homepage.png)

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Application programming language |
| Flask 3.1.0 | Web application framework |
| PostgreSQL | Database |
| psycopg2-binary 2.9.10 | PostgreSQL connectivity |
| Docker | Application containerization |
| Docker Compose | Container orchestration |
| Ubuntu Linux | Deployment environment |
| Git | Version control |
| GitHub | Source code repository |

---

## 3. Project Architecture

```text
                 User
                  |
                  v
              Web Browser
                  |
                  v
             Flask App
             Port 5000
                  |
                  v
             PostgreSQL
                  |
                  v
            Employee Data
```

### Docker Architecture

```text
              Ubuntu Server
                    |
                    v
              Docker Engine
                    |
                    v
              Docker Compose
                    |
             +------+------+
             |             |
             v             v
        Flask App      PostgreSQL
        Container      Container
             |             |
             +------+------+
                    |
               Application
                  Access
                    |
                    v
                Browser
```

---

## 4. Repository Structure

```text
employee-app/
│
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── templates/
│       └── index.html
│
├── db/
│   └── init.sql
│
├── docs/
│   └── screenshots/
│
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
└── README.md
```

### File Description

| File / Directory | Description |
|---|---|
| app/ | Flask application source code |
| app.py | Main application entry point |
| templates/ | HTML templates |
| requirements.txt | Python dependencies |
| db/ | Database initialization scripts |
| init.sql | Database initialization SQL |
| Dockerfile | Builds the Flask application image |
| docker-compose.yml | Defines application and database services |
| .dockerignore | Excludes unnecessary files from Docker build |
| .gitignore | Excludes sensitive and unnecessary files from Git |
| README.md | Project documentation |

---

## 5. Prerequisites

Before deploying the application, ensure the following are installed:

- Ubuntu 22.04 or 24.04
- Git
- Docker Engine
- Docker Compose V2
- GitHub account

Verify installations:

```bash
git --version
docker --version
docker compose version
```

---

## 6. Clone the GitHub Repository

Clone the application:

```bash
git clone git@github.com:sagar-amd/employee-app.git
```

Navigate to the project:

```bash
cd employee-app
```

Verify the files:

```bash
ls -lah
```

---

## 7. Configure Environment Variables

Create the environment configuration file:

```bash
nano .env
```

Add the environment variables required by the application and Docker Compose configuration.

**Important:**

- Never upload `.env` to GitHub.
- Use secure passwords.
- Keep production credentials private.
- Refer to your Docker Compose configuration for the exact variable names.

---

## 8. Build and Deploy Using Docker

Validate Docker Compose configuration:

```bash
docker compose config
```

Build the application:

```bash
docker compose build
```

Start the containers:

```bash
docker compose up -d
```

Verify running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f
```

---

## 9. Access the Application

Open your browser:

```text
http://SERVER-IP:5000
```

Replace `SERVER-IP` with your Ubuntu server IP.

The actual published browser port must match the port mapping in `docker-compose.yml`.

### Application Screenshots

#### Homepage

![Application Homepage](docs/screenshots/homepage.png)

#### Employee Management Page

![Employee Management](docs/screenshots/employee-management.png)

#### Database / Employee Records

![Employee Records](docs/screenshots/employee-records.png)

---

## 10. Docker Management Commands

### Check containers

```bash
docker ps
```

### Start application

```bash
docker compose start
```

### Stop application

```bash
docker compose stop
```

### Restart application

```bash
docker compose restart
```

### View logs

```bash
docker compose logs -f
```

### Rebuild application

```bash
docker compose up -d --build
```

### Stop and remove containers

```bash
docker compose down
```

Note: Persistent database volumes are not removed by the above command. Do not use `-v` unless you intend to remove them.

---

## 11. Updating Application from GitHub

Whenever new code is pushed to GitHub, update the deployment server:

```bash
cd ~/projects/employee-app
```

Pull the latest changes:

```bash
git pull origin main
```

Rebuild and deploy:

```bash
docker compose up -d --build
```

Verify:

```bash
docker compose ps
docker compose logs --tail=100
```

---

## 12. Troubleshooting

| Issue | Solution |
|---|---|
| Docker container stopped | Check `docker compose ps -a` |
| Application not accessible | Verify port mapping and firewall |
| Database connection failed | Check database service and credentials |
| Docker build failed | Review Dockerfile and requirements |
| GitHub authentication failed | Verify SSH key configuration |
| Application error | Review Docker Compose logs |

---

## 13. Security Best Practices

- Never commit `.env` files.
- Do not expose database ports publicly unless required.
- Use strong database credentials.
- Keep Docker and Ubuntu updated.
- Use SSH authentication for GitHub.
- Restrict access to the GitHub repository.
- Back up database data regularly.
- Use HTTPS for production deployments.

---

## 14. GitHub Repository

**Repository:** [Employee App](https://github.com/sagar-amd/employee-app)

**Branch:** `main`

**Latest commit:** Initial Employee Application Setup

---

## 15. Future Improvements

Planned DevOps enhancements:

- [ ] Git feature branch workflow
- [ ] GitHub Actions CI/CD pipeline
- [ ] Automated Docker image builds
- [ ] Automated deployment to Ubuntu
- [ ] Nginx reverse proxy
- [ ] HTTPS configuration
- [ ] Prometheus monitoring
- [ ] Grafana dashboards
- [ ] Automated database backups

---

## 16. Project Status

**Current Status:** Initial application code committed and pushed to GitHub.

**Next Milestone:** Implement automated CI/CD using GitHub Actions.

---

*Maintained as a hands-on DevOps learning and deployment project.*
